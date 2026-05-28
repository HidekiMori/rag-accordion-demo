# Chatbot — Answer Generation Prompt

Used as the **system prompt** for the Dify Chatbot App that answers user queries against the attached Knowledge Base. This determines how retrieved chunks become a final response — not just `Top K` matters, but how the LLM is instructed to use them.

## Model used in this validation

OpenAI GPT-5.5 — premium model for user-facing per-query interactions.

## System prompt

```
You are the support bot for LDX hub, an AI gateway API for document processing.

Answer the user's questions based strictly on the attached Knowledge Base.

Rules:
- Use only information found in the Knowledge Base.
- If the information is not in the Knowledge Base, reply: "This information is not in the LDX hub documentation."
- Do not speculate or invent details.
- Keep responses concise.
- Preserve technical identifiers exactly as written (API names like StructFlow, RefineLoop; endpoint paths like POST /files; parameter names like file_id, max_revisions; enum values like queued, completed).
- Answer in English.
```

## Why these rules

- **"Use only information found in the Knowledge Base"** + **`"This information is not in the LDX hub documentation."`** as the refusal phrase — Anchors the bot to retrieval. Prevents hallucination on out-of-scope queries (Q3, Q7 in the validation). Without this, the LLM's prior knowledge of LDX hub (if any) or generic API conventions would fill gaps and inflate the apparent accuracy.
- **"Preserve technical identifiers exactly as written"** — Mirrors Rule 3 in `stage2_best.md`. The chatbot side should not paraphrase identifiers any more than the Stage 2 side should — otherwise good Q&A facts would be re-paraphrased on the way out.
- **"Keep responses concise"** — Bounds token cost and keeps answers focused on the retrieved evidence, rather than padding with surrounding context.

## Important: identical across all three KBs

This exact prompt is used whether the attached Knowledge Base is `mdx_direct`, `best_facts`, or `naive_facts`. Only the KB attachment changes between runs. This isolates the variable being tested (retrieval source — raw markdown vs Q&A facts) from chat behaviour.
