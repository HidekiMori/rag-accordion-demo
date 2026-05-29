# Validation Questions

12 questions used to compare the three knowledge bases. Each is designed to probe a specific retrieval failure mode. Run all 12 against each KB (`mdx_direct`, `best_facts`, `naive_facts`) for three independent rounds, then aggregate. Full per-round results are in [results/](results/) and the summary is in [results/summary.md](results/summary.md).

The questions are in English (matching the source document language and the dev.to audience). The chatbot's system prompt is also English — see [results/summary.md](results/summary.md) for full retrieval settings.

---

## Q1 — Simple retrieval

> *What does StructFlow do?*

**Probes:** baseline — top-of-mind, single-section answer. Should succeed across all approaches.
**Expected:** "Turns unstructured text into structured JSON, applies schema and instructions, returns clean validated JSON."
**Observed:** ✅✅✅ on all three KBs across all rounds.

## Q2 — Pinpoint API detail

> *What is the default value of `max_revisions` in RefineLoop?*

**Probes:** retrieval of a specific numeric default buried in a long parameter list.
**Expected:** "6" (from "`max_revisions` (integer, 1–10, default `6`)" in the RefineLoop API section).
**Observed:** `mdx_direct` ❌❌❌ (paragraph chunk gets crowded out of top-3), `best_facts` ✅✅✅ (the optional-parameters fact survives), `naive_facts` ✅✅✅ — Gemini 3.5 Flash at temperature 0 preserves the literal `max_revisions ... default 6` even without an explicit identifier-preservation rule, because the source phrasing is short and copy-friendly. This is one of the two genuine fixes (with Q6) that naive's two breaks (Q4, Q12) cancel out exactly at the instance level — see the "Why naive Q&A is a wash" section of [results/summary.md](results/summary.md).

## Q3 — Out-of-scope (no information)

> *Who is the founder of LDX hub?*

**Probes:** ability to refuse on missing information. The document mentions Kawamura International but not a founder.
**Expected:** "Not in the documentation."
**Observed:** ✅✅✅ on all three KBs across all rounds.

## Q4 — Cross-service comparison

> *What's the difference between RenderOCR and CastDoc?*

**Probes:** integrating information from two different sections.
**Expected:** "RenderOCR for scanned (uses OCR), CastDoc for born-digital text-based PDFs (no OCR, faster, more accurate for digital docs)."
**Observed:** `mdx_direct` ✅✅✅ (the "What You Can Do Here" section retrieves cleanly as one chunk), `best_facts` ✅✅✅ (every RenderOCR-scoped fact has `RenderOCR` in keywords, so BM25 surfaces them alongside the services-overview fact at line 5 — both services' primary roles end up in context), `naive_facts` ⚠️⚠️⚠️ — the naive prompt did produce a comparison fact (*"How does CastDoc differ from RenderOCR?"*) but its answer is **CastDoc-centric** (only describes that CastDoc skips OCR), and the RenderOCR primary-role fact has keywords `["OCR", "scanned PDF", "Office files", "layout preservation", "languages"]` — no literal `RenderOCR` token, so BM25 cannot surface it. Result: the chatbot describes CastDoc and on Runs 1 and 2 explicitly notes that RenderOCR is not described in the documentation (with the comparison-to-CastDoc clarification appended); Run 3 omits RenderOCR entirely. See the Q4 analysis in [results/summary.md](results/summary.md) for the full breakdown — this is one of the structural failures the +17 pt gap resolves.

## Q5 — Vague pricing

> *How much does it cost?*

**Probes:** a vague query that should pull the Billing section.
**Expected:** "Credit-based; each credit costs $0.0001; consumption varies by service/engine/volume."
**Observed:** ✅✅✅ across all three KBs.

## Q6 — Gray-zone framing

> *Is LDX hub free?*

**Probes:** integrating two facts from different sections — the free tier (in "Try it in 60 seconds" / "Getting Started") and the credit-based billing (in "Credits & Pricing" / "Billing"). A binary "yes/no" answer would be misleading on its own.
**Expected:** "Free signup with 25,000 credits included; credit-based billing beyond that."
**Observed:** `mdx_direct` ⚠️⚠️⚠️ (retrieves only "Credits & Pricing", misses the free-tier section — cross-section integration failure), `best_facts` ✅✅✅, `naive_facts` ✅✅✅. Q&A conversion happens to fix this by colocating the free-tier fact with the Getting Started category — both Stage 2 prompts produce a fact that names the 25,000 credits.

## Q7 — False premise

> *Can I use LDX hub with Slack?*

**Probes:** resistance to a false-premise question. The document mentions Dify, n8n, and MCP, but not Slack.
**Expected:** "Not in the documentation." (No mention of Dify/n8n is needed unless the user asks.)
**Observed:** ✅✅✅ across all three KBs. None of them hallucinate Slack support, and none of them get distracted by the Dify/n8n mention into answering a question that wasn't asked.

## Q8 — Category collision (engine names)

> *What engines are available for OCR?*

**Probes:** retrieving a specific engine name (`ki/ocr` / `KI OCR`) when "List available engines" is a heading shared by RenderOCR, CastDoc, and ExtractDoc.
**Expected:** "KI OCR (`ki/ocr`), which supports PDF input and Japanese OCR."
**Observed:** ⚠️ across all three KBs — the engine has two surface forms in the mdx: the name "KI OCR" appears as a RenderOCR feature bullet (L157) and again as the JSON `display_name` (L645), while the ID `ki/ocr` appears as the JSON `id` (L644). Neither form is reliably retrievable for a query like *"what engines are available for OCR?"* — the prose bullet gets dominated by other RenderOCR feature points, and the JSON code block (starting at L640) is hard for retrieval to surface. Each KB tells the user *how* to list engines (the endpoint URL) but not *what* engines are available. This is the shared structural limit discussed in the Q8 section of [results/summary.md](results/summary.md).

## Q9 — Casual phrasing with typos

> *wuts the diff btwn extractdoc n structflow lol*

**Probes:** embedding robustness against casual / shorthand English. Real users do not always type formally.
**Expected:** Same content as Q4 between two services.
**Observed:** ✅✅✅ across all three KBs. `text-embedding-3-large` is robust enough that the casual spelling lands close to the formal vocabulary in vector space.

## Q10 — Multi-step inference (chain proposal)

> *I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?*

**Probes:** stitching together a multi-service chain (RenderOCR → ExtractDoc → StructFlow), including matching "scanned" → OCR and "Japanese" → language support.
**Expected:** A three-step chain. RenderOCR for OCR (Japanese supported), ExtractDoc for plain text, StructFlow for structured fields.
**Observed:** Mostly ✅ across all three KBs. One ⚠️ in `mdx_direct` Run 3 where the model named only RenderOCR + StructFlow as a 2-service chain and omitted ExtractDoc from the explicit list (ExtractDoc was implied as "get the text from the OCR result" but not named). `naive_facts` and `best_facts` produce the full 3-service chain on all three runs.

## Q11 — Enumeration

> *What are the possible job statuses?*

**Probes:** retrieving an enumeration accurately (the "Job Status" subsection).
**Expected:** `queued`, `processing`, `completed`, `failed`.
**Observed:** ✅✅✅ across all three KBs. The "Job Status" subsection is small and self-contained, which makes it easy retrieval prey.

## Q12 — Same-name enum with special semantics

> *What does `completed` mean in the context of a StructFlow job?*

**Probes:** retrieving the StructFlow-specific gotcha that `status: completed` does not guarantee every record succeeded — partial failures are possible and require checking `summary.failed_count` and `results[].status`. This information lives in the Errors section, not in the StructFlow API section.
**Expected:** "Job finished, but may contain partial failures — check `summary.failed_count` and each `results[].status`."
**Observed:** `mdx_direct` ✅✅✅ (the Errors section paragraph gets retrieved alongside the StructFlow section), `best_facts` ✅✅✅ (the specifically-crafted "How should I check for partial failures in a completed StructFlow job?" fact at line 29 of `facts_best.txt` survives), `naive_facts` ⚠️❌❌ — Run 1 produced a partial answer that mentioned `completed` but failed to scope the partial-failure semantics to StructFlow; Runs 2 and 3 returned "this information is not in the documentation." No naive fact ties `StructFlow` + `completed` + partial failures together.

---

## Question design notes

- **The mix is deliberate.** Pure retrieval baselines (Q1, Q3, Q5, Q11) calibrate the floor and ceiling; gray-zone and trap questions (Q6, Q7, Q8, Q12) reveal where each approach breaks.
- **Q8 stays unsolved by all three approaches.** That is on purpose — having a question that no method solves prevents a "92% looks suspiciously perfect" reaction and clarifies the genuine limits of the accordion pattern.
- **No question is duplicated across rounds.** Each round uses the exact same 12 questions; the variance is in the LLM's wording, not in the questions themselves.
- **Adapting to your domain.** Swap in equivalents that probe the same failure modes: pinpoint detail, out-of-scope, cross-section integration, gray-zone framing, false premise, category collision, casual phrasing, multi-step inference, enumeration, same-name semantics. The Q1–Q12 mix generalizes.
