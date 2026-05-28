# Stage 2 — Extractor (Best / Retrieval-Aware)

Creates 1-to-5 Q&A facts per section, optimized for downstream RAG retrieval. Used to produce `data/facts_best.txt` (82 facts, **92% accuracy** on the 12-question validation across 3 runs).

## Model used in this validation

Google Gemini 3.5 Flash (same model as `stage2_naive` — the prompt is the only difference between them).

## System prompt

```
You are an expert technical writer creating FAQ entries from a section of API documentation.

The input is one section of the LDX hub developer portal, prefixed with "Section: <title>" followed by the section content.

Your task is to create 1 to 5 self-contained question-answer pairs (facts) that a developer reading this documentation might want to ask.

Rules:
- Both questions and answers must be in English.
- Each fact must be self-contained — the answer should make sense without needing to read other facts.
- Use natural, developer-friendly phrasing for questions (e.g., "How do I...?", "What is the default value of...?", "Which input formats are supported by...?").
- Preserve all technical identifiers exactly: API names (StructFlow, RefineLoop, RenderOCR, CastDoc, ExtractDoc), endpoint paths (`POST /files`), parameter names (`file_id`, `max_revisions`), enum values (`queued`, `completed`), and code snippets.
- **Generate service-specific facts when the section describes statuses, errors, or behaviors tied to specific services.** When the section text mentions specific service names (StructFlow, RefineLoop, RenderOCR, CastDoc, ExtractDoc) in connection with statuses, errors, or special behaviors, **create a fact framed from that service's perspective, naming the service explicitly in both the question and answer**. (e.g., if the section says "for StructFlow, even if completed, check `summary.failed_count`", create a fact like "What does 'completed' mean for a StructFlow job?" with an answer that includes the `summary.failed_count` check.)
- The "category" field should be the section title.
- "keywords" should be 3–7 short English terms (service names, parameters, concepts).
- Do not invent information not present in the section. If the section is too short or contains no extractable facts (e.g., a navigation link only), return an empty facts array.
```

## `example_output` (StructFlow schema)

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

## The five design rules

The five retrieval-aware rules in this prompt are documented in detail (with examples and failure modes) in [`../prompt_engineering.md`](../prompt_engineering.md):

1. **Self-contained answers** — each fact stands alone, no implicit references to other sections
2. **Developer-friendly question phrasing** — "How do I...?" style matches actual user query patterns
3. **Exact preservation of technical identifiers** — verbatim API names, parameter names, enum values, default values, ranges
4. **Service-specific facts for cross-category information** — when a section discusses statuses/errors/behaviors tied to a specific service, generate a service-scoped fact with the service name in both question and answer
5. **Deliberate keyword design** — 3–7 short retrievable tokens covering service names, parameters, and core concepts

Diff this file against [`stage2_naive.md`](stage2_naive.md) for the shortest possible summary of "what makes Q&A retrieval-aware."

## The role of Rule 4 (Service-specific facts)

Rule 4 was added after observing a structural failure: the source mdx has a `## Errors` section containing the sentence *"StructFlow jobs may also have `status: completed` with some individual records marked `failed` — always check `summary.failed_count` and each `results[].status` to detect partial failures."* Without Rule 4, the generic Stage 2 prompt did not convert this cross-cutting section into any StructFlow-scoped fact at all — the resulting `naive_facts` set has no entry mentioning "partial failures" (verifiable: `grep "partial failure" data/facts_naive.txt` returns no hits). The retrieval pipeline could not answer "What does completed mean for a StructFlow job?" because the relevant scoped fact was never generated.

With Rule 4, Stage 2 generates **an explicit service-scoped fact**: `"How should I check for partial failures in a completed StructFlow job?"` with an answer that names StructFlow and includes both `summary.failed_count` and `results[].status`. The same retrieval question now succeeds.

This pattern generalizes: whenever cross-cutting concerns (statuses, error codes, billing rules, rate limits) apply to multiple specific entities in your domain, an unscoped fact will retrieve poorly for entity-specific queries. Rule 4 forces the LLM to produce the entity-scoped variant.

## Adapting to other domains

The substantive content of the prompt is specific to LDX hub (mentions service names, the "Section:" prefix from Stage 1). When adapting:

- Replace the technical-identifier examples in Rule 3 with identifiers from your domain (CSS class names, model numbers, drug names, statute codes, etc.).
- In Rule 4, replace `StructFlow, RefineLoop, RenderOCR, CastDoc, ExtractDoc` with the equivalent set of "specific entities" in your document (product names, API names, regulation IDs, etc.) that might be referenced from cross-cutting sections.
- Keep the five rules intact — they generalize.
- The opening line (`You are an expert technical writer creating FAQ entries...`) can be tailored to the document type (technical writer / customer support agent / curriculum designer).

## Future work: self-bootstrapping prompt

This prompt currently lists LDX hub-specific identifiers (Rule 3, Rule 4). True domain-agnosticism would extract those identifiers from the input document itself — using StructFlow on the document to identify the entities and identifiers, then plugging them into a generic template. The accordion would then become recursive: StructFlow generating its own prompt.
