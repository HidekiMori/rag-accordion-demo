# Prompt Engineering for Retrieval-Aware Q&A

The accordion pattern (segment → extract → flatten) is a mechanism. It produces 1-line-per-fact JSONL from any document — markdown, HTML, plain text, or extracted text from PDF/DOCX/XLSX/PPTX. But the mechanism is **neutral**: pair it with a generic Stage 2 prompt and the retrieval performance is operationally indistinguishable from raw chunking ([results/summary.md](results/summary.md) shows `mdx_direct` at 72% and `naive_facts` at 75% — naive *fixes* two questions and *breaks* two others, which cancel exactly, and the residual +3 pt is run variance on a single question, not a retrieval gain).

What turns the mechanism into a **+17 pt lift over naive Q&A** (and **+20 pt over raw markdown**) is **prompt design**.

This document is about the five rules in [`prompts/stage2_best.md`](prompts/stage2_best.md) — what each rule does, why it works, and what fails when it is missing. The contrast comes from a real comparison: same document, same Stage 2 LLM (Gemini 3.5 Flash), same embedding (`text-embedding-3-large`), same retrieval (Hybrid Search Weighted Score 0.7/0.3), same chatbot LLM (GPT-5.5). Only the Stage 2 prompt differs.

**A note on attribution.** In *this* validation, the entire +17 pt best-vs-naive gain is produced by **Rule 4** (which fixes Q12) and **Rule 5** (which fixes Q4) — each worth +3 instances, +6 total. Rules 1–3 measured **zero net contribution**, because Gemini 3.5 Flash at temperature 0 already satisfied them on this input (it kept facts self-contained, phrased them as questions, and preserved identifiers without being told to). They are documented here not because they moved the needle on these 12 questions, but because they are the rules that stop the needle from moving the *wrong* way when the model, the temperature, or the source document changes. Rules 4 and 5 are the ones that demonstrably mattered here; Rules 1–3 are robustness insurance.

## The five rules

### Rule 1 — Self-contained answers

> *Each fact must be self-contained — the answer should make sense without needing to read other facts.*

**Why it works.** Hybrid Search returns the top-3 chunks for the LLM. If the answer is split across multiple facts ("this is the default" + "the parameter is `max_revisions`" + "RefineLoop accepts these settings"), retrieval has to pull all three, and that does not always happen. When each fact carries its own complete picture, one chunk is enough.

**Failure mode without it.** If a generic prompt produces short, fragmented facts where related information lands in separate entries (e.g., one fact stating "X has a default value" and another stating "the default value is Y" — a hypothetical split that didn't actually occur in our `naive_facts` set, since Gemini 3.5 Flash at temperature 0 tends to keep these together, but is the failure mode this rule prevents), retrieval has to pull both into the top-3 — and one of them may be displaced by an unrelated chunk that happens to score higher on either the vector or BM25 side. When each fact carries the full picture in one place, retrieval only needs to land on that one entry.

**Example.** The `best_facts` entry at line 24 of `facts_best.txt` answers Q11 ("What are the possible job statuses?") in a single self-contained fact:

```json
{
  "question": "What are the possible job statuses in LDX hub and what do they mean?",
  "answer": "The possible job statuses are: `queued` (job accepted and waiting to be processed), `processing` (job is currently being processed), `completed` (job finished successfully), and `failed` (job failed before processing started).",
  "category": "Job Status",
  "keywords": ["Job Status", "queued", "processing", "completed", "failed"]
}
```

Self-contained: it names every status value and what each means in one fact. Retrieval only has to find this one entry to answer the question fully.

### Rule 2 — Developer-friendly question phrasing

> *Use natural, developer-friendly phrasing for questions (e.g., "How do I...?", "What is the default value of...?", "Which input formats are supported by...?").*

**Why it works.** Embeddings reward semantic similarity. If the generated questions are phrased the way real users actually ask things, then a user query like *"What is the default value of `max_revisions`?"* lands close to a well-phrased indexed fact in vector space — e.g., the actual `best_facts` entry at line 50, *"What is the default value and purpose of the max_revisions parameter in RefineLoop?"*, which shares the user's `default value of max_revisions` phrasing. Generic phrasings ("Explain the configuration of...") sit further away from real questions.

**Failure mode without it.** Without explicit phrasing guidance, the LLM often produces declarative or summary-style questions ("Describe the parameters..."), which embed less well against how users actually phrase queries.

### Rule 3 — Exact preservation of technical identifiers

> *Preserve all technical identifiers exactly: API names (StructFlow, RefineLoop, ...), endpoint paths (`POST /files`), parameter names (`file_id`, `max_revisions`), enum values (`queued`, `completed`), and code snippets.*

**Why it works.** Hybrid Search has two halves: vector and keyword. The keyword half is a literal-token match (BM25-style). `max_revisions`, `results[].status`, `summary.failed_count`, `ki/ocr` — these strings only match retrieval if they appear verbatim. Paraphrased ("the revision count parameter", "the status of each individual result") loses the keyword half completely.

**Failure mode without it.** The LLM naturally tries to be helpful and rephrases technical terms in plain English. Identifiers vanish from the indexed text and the keyword channel of Hybrid Search stops contributing. The vector half can sometimes carry it, but the combined score drops.

**Example.** The `best_facts` entry at line 50 of `facts_best.txt` keeps the parameter identifier and its default value both literal:

```json
{
  "question": "What is the default value and purpose of the max_revisions parameter in RefineLoop?",
  "answer": "The `max_revisions` parameter is an optional integer (ranging from 1 to 10) that specifies the maximum number of revision iterations per segment. Its default value is `6`.",
  "category": "Create a RefineLoop job",
  "keywords": ["RefineLoop", "max_revisions", "iterations"]
}
```

That single fact resolves Q2 because the literal tokens `max_revisions` and `6` are both present and indexed. `naive_facts` also produced a fact containing both tokens (its question framing is *"What does the 'max_revisions' parameter control in a RefineLoop job?"* — different angle, same identifiers), so Q2 happens to succeed in `naive_facts` too. The reason is that Gemini 3.5 Flash at temperature 0 tends to copy short identifier strings verbatim even without an explicit rule. Rule 3 *would* become load-bearing if the model paraphrased identifiers — but at temperature 0 on this input it didn't, so on these 12 questions Rule 3 is insurance rather than the decisive factor. (Q12, the hardest identifier case, is driven by Rule 4's service-scoping, not Rule 3 — see the next section.)

### Rule 4 — Service-specific facts for cross-category information

> *When a section discusses statuses, errors, or behaviors tied to a specific service, generate a service-scoped fact with the service name in both question and answer.*

**Why it works.** Source documents often place cross-cutting information (errors, statuses, billing) in standalone sections away from the services they affect. The mdx in this validation has a `## Errors` section containing: *"StructFlow jobs may also have `status: completed` with some individual records marked `failed` — always check `summary.failed_count` and each `results[].status` to detect partial failures."* — but the section header is just "Errors", not "StructFlow errors". Without an explicit rule to produce service-scoped variants, the Stage 2 extractor processes such cross-cutting content inconsistently: in our `naive_facts` run, it skipped the partial-failure content entirely (`grep "partial failure" data/facts_naive.txt` returns no hits). The retrieval pipeline cannot then answer *"What does `completed` mean for a StructFlow job?"* because no indexed fact connects `completed`, `StructFlow`, and partial failures in the same line.

**Failure mode without it.** Q12 achieves 0/3 ✅ in `naive_facts` (⚠️/❌/❌ across runs — no service-scoped `completed` fact and no `partial failure` fact exist in the KB. On Run 1, retrieval falls back to polling/download-focused StructFlow facts; the chatbot can describe what `completed` means in terms of result retrieval but misses the partial-failure warning entirely (⚠️). On Runs 2 and 3, no usable fact wins retrieval, and the chatbot returns "not in the documentation" (❌)). In `mdx_direct`, Q12 happens to succeed 3/3 because the literal Errors-section paragraph gets retrieved alongside the StructFlow chunks — but this is incidental, not by design, and depends on the chunk boundaries preserving the StructFlow scope. Q12 goes to ✅ in `best_facts`. (Q4's failure mode is different — it's driven by keyword design rather than service scoping; see the Q4 section in [`results/summary.md`](results/summary.md).)

**Example.** The `best_facts` entry at line 29 of `facts_best.txt` that wins Q12:

```json
{
  "question": "How should I check for partial failures in a completed StructFlow job?",
  "answer": "For StructFlow, even if a job has a status of `completed`, some individual records may have failed. You should always check `summary.failed_count` and the `status` of each item in the `results[]` array to detect partial failures.",
  "category": "Errors",
  "keywords": ["StructFlow", "completed", "summary.failed_count", "results[].status", "partial failures"]
}
```

Without Rule 4, this fact is generic. With Rule 4, `StructFlow` and `completed` appear in the same question — and that is what the embedding needs to match a user query of the same shape.

### Rule 5 — Deliberate keyword design

> *`keywords` should be 3–7 short English terms (service names, parameters, concepts).*

**Why it works.** The `keywords` field is the most concentrated retrieval surface in the entire fact. It is short, it lives at the end of the JSON line, and it is direct ammunition for the keyword channel of Hybrid Search. Five well-chosen terms here can be more useful than another full paragraph of prose.

**Failure mode without it.** Without explicit guidance, the LLM tends to put loose, descriptive keywords (e.g., `["wait", "connection", "timeout", "polling"]` — `naive_facts` keywords for a fact about `wait=10`, line 2 of `facts_naive.txt`, where only `wait` is LDX hub-specific and the rest is generic networking vocabulary) instead of precise, retrievable tokens (e.g., `["StructFlow", "curl", "job_id", "wait"]` — `best_facts` keywords for a fact covering the same `wait=10` topic, line 1 of `facts_best.txt`). The looser the keywords, the less the keyword channel contributes.

**Example.** Compare the keywords for the same `wait=10` topic in each KB:

| Version | `keywords` (verbatim from the fact) |
|---|---|
| `best_facts` | `["StructFlow", "curl", "job_id", "wait"]` |
| `naive_facts` | `["wait", "connection", "timeout", "polling"]` |

The best version includes the service name (`StructFlow`) and the resource (`job_id`) — tokens that real LDX hub users will type. The naive version uses generic networking vocabulary (`connection`, `timeout`, `polling`) that does not point at LDX hub specifically.

**Real-validation impact.** This rule is the one that ended up pinning Q4 (RenderOCR vs CastDoc) at ⚠️⚠️⚠️ in `naive_facts`. The naive prompt did generate a RenderOCR primary-role fact (line 7 of `facts_naive.txt`, *"What is RenderOCR and what formats does it support?"*), but its keywords were `["OCR", "scanned PDF", "Office files", "layout preservation", "languages"]` — no literal `RenderOCR` token in the keyword field. The keyword channel of Hybrid Search therefore contributes far less when the query is `RenderOCR`, and the vector half alone is not enough to lift this fact into the top-3 consistently. The `best_facts` set splits the same information across several service-scoped facts — services overview (line 5), RenderOCR formats (line 10), RenderOCR languages (line 11) — and each RenderOCR-scoped fact carries `RenderOCR` in its keywords. The formats fact, for example, uses `["RenderOCR", "PDF", "DOCX", "XLSX", "PPTX"]`, and BM25 surfaces it cleanly. See the Q4 section in [`results/summary.md`](results/summary.md) for the full breakdown.

**Note on the 3–7 range.** The 3–7 token count is a guideline, not a hard cap. Two facts in `facts_best.txt` (lines 19 and 73) carry 8 keywords each because they enumerate all five LDX hub services (MCP fact) or both input and output formats (ExtractDoc fact) — the natural cardinality of the topic exceeds 7, and forcing a cut would drop retrievable tokens.

## Side-by-side: what survives Q12

We use Q12 instead of Q2 because Q2 happens to succeed in `naive_facts` too — Gemini 3.5 Flash at temperature 0 preserves `max_revisions` and `6` verbatim even without an explicit rule, so the rules' effect isn't visible in Q2's grade. Q12 is where the difference becomes structural and reproducible across runs.

**Question (user):** *What does `completed` mean in the context of a StructFlow job?*

**Source mdx (excerpt from the cross-cutting Errors section):**
> StructFlow jobs may also have `status: completed` with some individual records marked `failed` — always check `summary.failed_count` and each `results[].status` to detect partial failures.

**`best_facts` retrieves** (fact at line 29 of `facts_best.txt`, category `Errors`):
> Q: *How should I check for partial failures in a completed StructFlow job?*
> A: *For StructFlow, even if a job has a status of `completed`, some individual records may have failed. You should always check `summary.failed_count` and the `status` of each item in the `results[]` array to detect partial failures.*
> Keywords: `StructFlow`, `completed`, `summary.failed_count`, `results[].status`, `partial failures`

The chatbot's answer is full and warns about partial failures. ✅✅✅ across all 3 runs.

**`naive_facts` retrieves:** there is no fact in `facts_naive.txt` that ties `StructFlow` + `completed` + partial failures together (verifiable by `grep "partial failure" data/facts_naive.txt` — no hits). On Run 1, the chatbot answer is built from polling/download-focused StructFlow facts (mentioning `GET /structflow/jobs/{job_id}` and `output_file_id`) — completeness of the answer is partial because the partial-failure warning never enters the context (⚠️). On Runs 2 and 3, no relevant fact wins retrieval at all, and the chatbot returns "This information is not in the LDX hub documentation" (❌). Result: ⚠️/❌/❌ across runs.

**`mdx_direct` retrieves:** the Errors-section paragraph happens to land in the same chunk as some StructFlow references, so the chatbot can stitch the answer together. ✅✅✅ across 3 runs — but this is incidental, not by design.

The structural difference: Rule 4 forced Stage 2 to generate a service-scoped fact (`StructFlow` named in both question and answer). The identifiers (`summary.failed_count`, `results[].status`, `completed`) stay verbatim too — but at temperature 0 Gemini preserves them even without an explicit Rule 3, so the decisive factor here is Rule 4's service-scoping, not identifier preservation. This is what resolves Q12 — one of the two questions behind the +17 pt gap between `best_facts` and `naive_facts` (the other is Q4, resolved by Rule 5; see the attribution note near the top).

## Applying these rules to your own document

When you adapt this pattern to a different document and a different domain, the five rules generalize. The checklist:

- [ ] **Self-contained** — would a human reading just this fact understand it without prior context?
- [ ] **Question phrasing** — does the `question` sound like something a real user of your product would type?
- [ ] **Identifier preservation** — would a `grep` for the technical name (a function name, a SKU, a section number) find this fact?
- [ ] **Service-scoped cross-cutting facts** — when your document has a generic "Errors" or "Limits" section, are the resulting facts tied back to the specific products/services they describe?
- [ ] **Keyword density** — are the 3–7 keywords words users will literally type, not generic synonyms?

If your domain has its own characteristic identifiers (CSS class names, model numbers, drug names, statute codes), Rule 3 can become the biggest single lever. It was insurance rather than load-bearing in *this* validation only because Gemini at temperature 0 preserved identifiers on its own — with a more paraphrase-prone model, a higher temperature, or an identifier-dense corpus, it carries real weight. The retrieval system already knows how to match strings; the prompt's job is to make sure the strings stay strings.

The full prompts used in the validation are in [`prompts/stage2_best.md`](prompts/stage2_best.md) (with all five rules) and [`prompts/stage2_naive.md`](prompts/stage2_naive.md) (without). Diffing them is the shortest possible summary of this document.
