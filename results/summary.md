# Validation Results — Summary

12 questions × 3 knowledge bases × 3 runs each = 108 chatbot responses, graded ✅ / ⚠️ / ❌.

## TL;DR

| Knowledge Base | Accuracy | vs `mdx_direct` |
|---|---|---|
| `mdx_direct` (raw Markdown chunks) | **72%** | — (baseline) |
| `naive_facts` (Q&A facts, generic prompt) | **75%** | **+3 pt** — operationally negligible, no real gain |
| `best_facts` (Q&A facts, retrieval-aware prompt) | **92%** | **+20 pt** (and +17 pt over `naive_facts`) |

**Headline:** Naive Q&A conversion gives you +3 pt — operationally negligible in this validation. A retrieval-aware Stage 2 prompt gives you +17 pt over naive and +20 pt over raw markdown. **The prompt design is what matters, not the Q&A format itself.**

## The three knowledge bases

All three are loaded into Dify as separate Knowledge Bases. The same chatbot, the same questions, the same `Top K=3` retrieval — only the data layer differs.

| KB | Source | Chunking | Notes |
|---|---|---|---|
| `mdx_direct` | `data/test_en_full.mdx` (821 lines, 25.8 KB) | Split on `\n\n`, 1024-token chunks, overlap 50 | Direct embedding of the source Markdown — the "do nothing fancy" baseline |
| `naive_facts` | `data/facts_naive.txt` (78 facts) | Split on `\n` (one fact per line), overlap 1 | Q&A facts generated from the same source via a **generic** Stage 2 prompt (see [`../prompts/stage2_naive.md`](../prompts/stage2_naive.md)) |
| `best_facts` | `data/facts_best.txt` (82 facts) | Split on `\n` (one fact per line), overlap 1 | Q&A facts generated via a **retrieval-aware** Stage 2 prompt (see [`../prompts/stage2_best.md`](../prompts/stage2_best.md)) |

Both fact KBs share the same Stage 1 output (`data/sections.jsonl`, 53 sections — see [`../prompts/stage1_segmenter.md`](../prompts/stage1_segmenter.md)). The Stage 2 prompt is the **only** difference between `naive_facts` and `best_facts`.

## The 12 questions

Designed to probe five hard retrieval challenges that frequently break naive RAG (the bolded ones below):

| # | Question type | Example |
|---|---|---|
| Q1, Q5, Q11 | Direct lookup | "What does StructFlow do?" |
| **Q2** | **Default value buried in parameter list** | "What is the default value of `max_revisions`?" |
| Q3, Q7 | Out-of-scope (correct refusal expected) | "Who is the founder of LDX hub?" |
| **Q4** | **Cross-service comparison** | "What's the difference between RenderOCR and CastDoc?" |
| Q6 | Implicit answer | "Is LDX hub free?" |
| **Q8** | **Hidden entity** (engine info scattered between a prose bullet at mdx L157 and a JSON response-example code block starting at mdx L640, with the `ki/ocr` entry at L644) | "What engines are available for OCR?" |
| Q9 | Cross-service comparison + casual phrasing (typo robustness) | "wuts the diff btwn extractdoc n structflow lol" |
| **Q10** | **End-to-end workflow synthesis** | "Scanned Japanese contracts — what's the flow?" |
| **Q12** | **Cross-cutting concern scoped to a specific service** | "What does `completed` mean for a StructFlow job?" |

Full list and prose: [`../test_questions.md`](../test_questions.md).

## Per-question results (3-run average)

| Q | `mdx_direct` | `naive_facts` | **`best_facts`** | Difficulty class |
|---|---|---|---|---|
| Q1 | ✅ | ✅ | ✅ | direct |
| **Q2** | **❌** | ✅ | ✅ | default-in-param-list |
| Q3 | ✅ | ✅ | ✅ | out-of-scope |
| **Q4** | ✅ | **⚠️** | ✅ | cross-service comparison |
| Q5 | ✅ | ✅ | ✅ | direct |
| Q6 | ⚠️ | ✅ | ✅ | implicit |
| Q7 | ✅ | ✅ | ✅ | out-of-scope |
| Q8 | ⚠️ | ⚠️ | ⚠️ | hidden entity (all 3 KBs tie — see analysis) |
| Q9 | ✅ | ✅ | ✅ | comparison (chainable) |
| Q10 | ✅/⚠️ | ✅ | ✅ | workflow synthesis |
| Q11 | ✅ | ✅ | ✅ | direct |
| **Q12** | ✅ | **⚠️/❌** | ✅ | cross-cutting → service-scoped |

(See `mdx_direct/run_*.md`, `best_facts/run_*.md`, `naive_facts/run_*.md` for verbatim chatbot responses.)

## Why naive Q&A is a wash (+3 pt is run variance, not a retrieval gain)

The +3 pt headline hides a *cancellation*. `naive_facts` genuinely fixes two questions and breaks two others; the remaining difference is run noise on a third. Counting at the instance level (✅ per run, out of 3):

| Question | `mdx_direct` | `naive_facts` | Instance change |
|---|---|---|---|
| Q2 (`max_revisions` default) | 0/3 | 3/3 | **+3 (genuine fix)** |
| Q6 (is LDX hub free?) | 0/3 | 3/3 | **+3 (genuine fix)** |
| Q4 (RenderOCR vs CastDoc) | 3/3 | 0/3 | **−3 (genuine break)** |
| Q12 (`completed` for StructFlow) | 3/3 | 0/3 | **−3 (genuine break)** |
| Q10 (scanned-JP-contracts workflow) | 2/3 | 3/3 | **+1 (mdx run variance)** |

The four genuine fix/break pairs (Q2, Q6, Q4, Q12) cancel **exactly** at the instance level: +3 +3 −3 −3 = 0. The entire +3 pt aggregate difference (naive 27/36 = 75% vs mdx 26/36 = 72%) comes from **Q10 alone** — where `mdx_direct` dropped to ⚠️ on Run 3 only (the ExtractDoc → StructFlow chain collapsed that single run) while `naive_facts` stayed ✅ across all three runs. That +1 instance is **mdx-side run variance, not a retrieval gain from Q&A conversion**.

In other words: naive Q&A conversion produces no genuine retrieval improvement here. It **shuffles where the failures land** (Q2/Q6 fixed, Q4/Q12 broken, net zero), and the headline +3 pt is run noise on Q10. That is the failure mode this experiment is designed to expose.

`best_facts` keeps Q2, Q6, Q4, and Q12 all ✅. The difference between `naive_facts` and `best_facts` is **the Stage 2 prompt**, nothing else — same Stage 1 output (53 sections), same LLM (Gemini 3.5 Flash), same chunking, same embeddings, same retrieval.

## Where the gains and losses come from

### Q2 (`mdx_direct` ❌ → both fact KBs ✅): chunking destroys parameter tables

The mdx contains `` `max_revisions` (integer, 1–10, default `6`) `` inside a long parameter list. The 1024-token chunking + 50-token overlap places `max_revisions` far from the surrounding context that explains "this is RefineLoop's parameter list." Embedding similarity for "default value of max_revisions" prefers chunks that mention "default" and "max_revisions" near each other — but the chunk that contains both is dominated by other parameters. Both fact KBs win this question because Q&A generation **promotes the default value into its own retrievable fact**.

### Q6 (`mdx_direct` ⚠️ → both fact KBs ✅): scattered facts need stitching

The mdx's Getting Started section invites the reader to sign up free with 25,000 credits included (no credit card required), while the credit-based pricing details live in a separate Credits & Pricing section. `mdx_direct` retrieves the pricing chunk and produces a contradictory answer ("credit-based billing... this information is not in the documentation"). Q&A generation pulls the free-tier fact into a single self-contained answer, regardless of prompt sophistication.

### Q4 (`mdx_direct` ✅ → `naive_facts` ⚠️ → `best_facts` ✅): Q&A conversion can *destroy* information

**The primary failure here is retrieval visibility, not missing knowledge** — the underlying facts exist in `naive_facts`, but they are not surfaced together. The root cause is a Rule 5 (keyword design) violation, with an asymmetric comparison fact compounding the gap.

The mdx has a "What You Can Do Here" section that describes all five services. The raw markdown retrieves cleanly. Both `naive_facts` and `best_facts` actually have similar facts about each service — the failure for `naive_facts` Q4 is not "comparison facts weren't generated" (one was: *"How does CastDoc differ from RenderOCR?"*) but rather two structural issues with the generated facts:

1. **The RenderOCR primary-role fact has a Rule 5 violation (primary cause)**: in `naive_facts`, the fact *"What is RenderOCR and what formats does it support?"* has keywords `["OCR", "scanned PDF", "Office files", "layout preservation", "languages"]` — the literal token `RenderOCR` is missing from the keyword field, so the keyword channel of Hybrid Search contributes far less when the query is `RenderOCR`. The vector half alone is not enough to consistently lift this fact into the top-3.
2. **The comparison fact is asymmetric (secondary cause)**: its answer is CastDoc-centric ("CastDoc converts text-based PDFs ... without OCR") and never describes RenderOCR's primary role (scanned-PDF/image OCR). A user asking *"What's the difference between RenderOCR and CastDoc?"* learns about CastDoc but not RenderOCR.

Result: `naive_facts` retrieves the CastDoc-centric comparison fact but not the RenderOCR-primary-role fact, and the chatbot can only describe CastDoc (⚠️⚠️⚠️ across runs — RenderOCR is sometimes explicitly tagged "not in the documentation").

`best_facts` resolves this through **Rule 5 (keyword design)**: every RenderOCR-scoped fact carries the literal `RenderOCR` token in keywords, so BM25 surfaces them cleanly. The structural improvement is not that `best_facts` has a single dedicated CastDoc-vs-RenderOCR fact — neither KB has one in that exact symmetric form. It is that `best_facts`'s service-scoped facts (services overview at `facts_best.txt` line 5, RenderOCR formats at line 10, etc.) actually get retrieved when the query mentions `RenderOCR`. The chatbot retrieves a combination of these, and both RenderOCR's and CastDoc's primary roles end up in context, producing a balanced ✅ answer.

This is the most important finding: **a generic Q&A pipeline can *lose* information that was retrievable in the raw document**, even when the underlying facts exist — because keyword design at fact-generation time determines retrievability later. The retrieval-aware prompt restores it.

### Q12 (`mdx_direct` ✅ → `naive_facts` ⚠️/❌ → `best_facts` ✅): cross-cutting concerns need scoping

The mdx has a `## Errors` section containing: *"StructFlow jobs may also have `status: completed` with some individual records marked `failed` — always check `summary.failed_count` and each `results[].status` to detect partial failures."*

`mdx_direct` retrieves this chunk on "completed StructFlow job" because the literal words are co-located in the markdown.

`naive_facts` does not produce any fact mentioning "partial failures" at all — verifiable with `grep "partial failure" data/facts_naive.txt` (no hits). The generic prompt converts the `## Errors` section into polling/download-focused StructFlow facts and never generates an error-handling fact tied to StructFlow's `completed` state. Retrieval on "StructFlow completed" lands on polling instructions, missing the partial-failure semantics entirely.

`best_facts` uses Rule 4 to force a scoped fact: *"How should I check for partial failures in a completed StructFlow job?"* — answer includes both StructFlow and `summary.failed_count`. Same source mdx, same retrieval pipeline — only the Stage 2 prompt differs.

### Q8 (all three KBs ⚠️): missing data is missing data

All three KBs fail to name specific OCR engines reliably. The mdx mentions "KI OCR" once in the RenderOCR section's bullet list (line 157: *"Powered by KI OCR, a battle-tested enterprise OCR engine"*), and the engine ID `ki/ocr` lives inside the JSON response example of `GET /renderocr/engines` (line 644). Neither location surfaces consistently for a query like "what engines are available for OCR?" — the prose bullet gets dominated by other RenderOCR feature points, and the JSON code block is hard for both raw chunking and Q&A generation to digest. Q&A conversion did not promote either form into a retrievable "OCR engine name" fact in this validation. (Future work: explicit code-block extraction, or a follow-up Stage 2 pass that lifts code-block entities into prose-style facts.)

## Setup

- **LLM**:
  - Chatbot (answer generation): OpenAI GPT-5.5 — premium for user-facing quality; volume is low (one answer per query), so cost is negligible. See [`../prompts/chatbot_system.md`](../prompts/chatbot_system.md) for the system prompt.
  - Stage 1 segmenter: Google Gemini 3.5 Flash — fast and cost-efficient. The Stage 1 prompt was iterated to stabilize the output. Earlier versions produced unstable section counts (24 sections vs 53 sections on the same input across runs); the final version produces 53 sections consistently across multiple runs at temperature 0. The committed `data/sections.jsonl` has md5 `c4a4f99e32c540d7b6222d34bf21e2c7`.
  - Stage 2 extractor: Google Gemini 3.5 Flash — used for **both** `naive_facts` and `best_facts`, so the LLM is not a confounding variable. The Stage 2 prompt is the only difference between them.

  Cross-vendor by design — LDX hub treats LLMs as swappable, so picking the right model per phase (premium for chat, fast for batch) is the boring default, not a compromise.
- **Embedding**: OpenAI `text-embedding-3-large` (default dimensions, no custom `dimensions` parameter), same for all 3 KBs.
- **Chunking**:
  - `mdx_direct`: separator `\n\n`, max 1024 tokens, overlap 50.
  - `naive_facts` and `best_facts`: separator `\n` (each fact on its own line), max 1024 tokens, overlap 1.
- **Retrieval**: Hybrid Search, Weighted Score (semantic 0.7 / keyword 0.3), Top K=3, High-quality mode.
- **All 3 KBs use the identical chatbot system prompt** — the only variable across runs is which KB is attached.

## Reproducibility

### Observed run-to-run consistency

Across 3 independent runs of the 12-question battery, per-KB consistency was:

| KB | Pattern across 3 runs | Notes |
|---|---|---|
| `best_facts` | Identical Grade pattern on all 12 questions across all 3 runs (11 ✅ + Q8 ⚠️) | Perfect reproducibility observed |
| `naive_facts` | 11 of 12 questions identical across runs; Q12 was ⚠️ on Run 1, ❌ on Runs 2 and 3 | Score stable at 75% strictly, but Q12 retrieval is stochastic — no fact in the KB ties StructFlow + completed + partial failures together, so which loosely-related fact wins each run shifts the grade |
| `mdx_direct` | 11 of 12 questions identical across runs; Q10 was ✅ on Runs 1 and 2, ⚠️ on Run 3 | Score 75%/75%/67%; Run 3's chatbot collapsed the 3-service workflow chain into 2 services, omitting ExtractDoc |

The +17 pt gap between `best_facts` and `naive_facts` (and the +20 pt gap vs `mdx_direct`) is **structural**: it reproduces across all 3 runs of all 3 KBs without exception. It is not statistical noise.

### Reproducing the artifacts

All inputs that produced these numbers are committed to this repo:

1. Source document → `data/test_en_full.mdx`
2. Stage 1 output (`data/sections.jsonl`, 53 sections, md5 `c4a4f99e32c540d7b6222d34bf21e2c7`)
3. Stage 2 best output (`data/facts_best.txt`, 82 facts)
4. Stage 2 naive output (`data/facts_naive.txt`, 78 facts)

Running the prompts in `../prompts/` on the same input with Gemini 3.5 Flash at temperature 0 should produce semantically equivalent files — LLM output at temperature 0 is highly consistent but not strictly byte-deterministic across runs.

## What's in this folder

- `summary.md` (this file) — headline numbers and analysis
- `mdx_direct/run_1.md`, `run_2.md`, `run_3.md` — verbatim chatbot responses for the 12 questions, 3 runs
- `best_facts/run_1.md`, `run_2.md`, `run_3.md` — same for the retrieval-aware KB
- `naive_facts/run_1.md`, `run_2.md`, `run_3.md` — same for the generic Q&A KB
