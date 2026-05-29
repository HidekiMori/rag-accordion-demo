# Stage 2 — Extractor (Naive / Baseline)

Creates Q&A facts from a section using a generic prompt — no retrieval-aware design. Used to produce `data/facts_naive.txt` (78 facts, **75% accuracy** on the 12-question validation across 3 runs).

This is the **baseline** — what an end user gets if they ask an LLM "make FAQ entries from this document" without thinking about retrieval. It is included to demonstrate that Q&A conversion **by itself is essentially neutral**: 75% vs `mdx_direct`'s 72% is a +3 pt difference that doesn't survive the question-by-question breakdown (naive *fixes* Q2 and Q6 but *breaks* Q4 and Q12 — these cancel exactly at the instance level, and the residual +3 pt is run variance on Q10, not a retrieval gain). The 17-point lift in [`stage2_best.md`](stage2_best.md) comes from prompt design, not from Q&A conversion as a technique.

## Model used in this validation

Google Gemini 3.5 Flash (same model as `stage2_best` — the prompt is the only difference).

## System prompt

```
You are a technical writer. The input is a section of API documentation, prefixed with "Section: <title>".

Create question-answer pairs (FAQ entries) from the section content.

For each pair, fill in:
- question: a question a reader might ask
- answer: the answer
- category: the section title
- keywords: related terms
```

## `example_output` (StructFlow schema)

Same as `stage2_best.md` — Structured Outputs guarantees the schema regardless of the prompt:

```json
{
  "facts": [
    {
      "question": "How do I authenticate API requests to LDX hub?",
      "answer": "Send your API key in the Authorization header as a Bearer token: `Authorization: Bearer YOUR_API_KEY`. API keys are available after subscription via the Developer Portal.",
      "category": "Authentication",
      "keywords": ["authentication", "API key", "Bearer token", "Authorization header"]
    }
  ]
}
```

## What this prompt deliberately omits

Compared to [`stage2_best.md`](stage2_best.md), this prompt drops:

- **"self-contained" requirement** → answers fragment across multiple facts; one fact may need another for context
- **"developer-friendly phrasing"** guidance → questions can be declarative or summary-style, missing the query patterns developers actually type
- **"preserve technical identifiers exactly"** → the LLM may paraphrase API names, parameters, enums (though Gemini 3.5 Flash with temperature 0 has a strong quote-verbatim bias that limits the damage)
- **"service-specific facts"** rule → cross-cutting concerns (e.g., partial failure semantics) are recorded generically, with no service-scoped variant. This is **one of the two largest sources** of the gap between `best` (92%) and `naive` (75%), tied with the keyword-design (Rule 5) violation that pins Q4 — both contribute roughly +3 ✅ each.
- **specific keyword design** (3–7 short tokens, service/parameter/concept) → keywords become loose descriptive phrases that retrieve less crisply

Each omission corresponds to a documented failure mode in [`../prompt_engineering.md`](../prompt_engineering.md).

## Observed effects in the validation

- **`category` happens to be clean** (e.g., `"Try it in 60 seconds"`, not `"## Try it in 60 seconds"`) because Stage 1 strips the leading `##`/`###` markers — that's a Stage 1 design choice, independent of the Stage 2 prompt.
- **Question phrasing happens to be developer-friendly anyway** — the LLM's prior knowledge of FAQ-style docs leaks in, so this rule's absence is barely felt in practice.
- **Technical identifiers are mostly preserved**. Gemini 3.5 Flash with temperature 0 quotes verbatim from short input, so even without Rule 3 the `max_revisions defaults to 6` fact survives (Q2 ✅ in `naive`).
- **Cross-cutting service-specific concerns are lost**: the `## Errors` section content (the StructFlow partial-failure warning) does not get converted into any StructFlow-scoped fact at all — `grep "partial failure" data/facts_naive.txt` returns no hits. The naive prompt converts the StructFlow API section into polling- and retrieval-focused facts (e.g., line 37 *"How can I check the status and results of a StructFlow job?"*, line 38 *"How do I retrieve the results if a StructFlow job was submitted with a file_id?"*), and the cross-cutting Errors content slips through without producing a *"What does completed mean for a StructFlow job?"* variant. This is the structural failure that drops Q12 to ⚠️ (run 1) / ❌ (runs 2-3) in this KB.
- **Cross-service comparisons are asymmetric**: the naive prompt produced a comparison fact for `## What You Can Do Here` (*"How does CastDoc differ from RenderOCR?"*) but its answer is **CastDoc-centric** (only describes that CastDoc skips OCR). It also produced individual service facts (e.g., *"What is RenderOCR and what formats does it support?"*) — but the RenderOCR fact's `keywords` list omits the literal token `RenderOCR` (`["OCR", "scanned PDF", "Office files", "layout preservation", "languages"]`), violating Rule 5. Result: a query like *"What's the difference between RenderOCR and CastDoc?"* retrieves the CastDoc-centric comparison fact but not the RenderOCR-primary-role fact, and the chatbot can only describe CastDoc. This is the structural failure that pins Q4 at ⚠️⚠️⚠️ in `naive_facts` despite having all the underlying information available.
- **Keyword design varies across facts**: sometimes topic-adequate (e.g., the StructFlow `wait=10` fact has `["wait", "connection", "timeout", "polling"]` — covers the topic but lacks the service name, with the rest being generic networking vocabulary), often misses the literal service-name token entirely (as seen with the RenderOCR primary-role fact above). This is what makes Q4 fail at retrieval despite the underlying facts being present.

The takeaway: the LLM has decent defaults, but without explicit guidance the defaults are **inconsistent across sections** — and inconsistency is what hurts retrieval. Consistency around service-scoping (Rule 4, which resolves Q12) and keyword design (Rule 5, which resolves Q4) is what produces the +17 pt lift.
