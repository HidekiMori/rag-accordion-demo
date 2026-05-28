# naive_facts (generic prompt) — Run 2

- **Knowledge Base**: `naive_facts` (Q&A facts generated via the generic Stage 2 prompt (baseline))
- **Facts in KB**: 78
- **Run timestamp**: 2026-05-28 09:34 JST
- **Chatbot**: GPT-5.5 with shared system prompt (see [`../../prompts/chatbot_system.md`](../../prompts/chatbot_system.md))
- **Retrieval**: Hybrid Search, semantic 0.7 / keyword 0.3, Top K=3, High-quality

## Summary

| Grade | Count |
|---|---|
| ✅ Correct | 9 |
| ⚠️ Partial | 2 |
| ❌ Failure | 1 |
| **Accuracy (strict)** | **9/12 = 75%** |

## Per-question detail

### Q1. What does StructFlow do?

**Grade**: ✅  ·  **Time**: 2.53s  ·  **Tokens**: 507

**Response**:

> StructFlow converts unstructured text into structured JSON. It works with major AI engines, guarantees output structure, supports batch processing via JSONL files, and uses a parallel processing engine for scale.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 2.58s  ·  **Tokens**: 591

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 2.22s  ·  **Tokens**: 616

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ⚠️  ·  **Time**: 2.98s  ·  **Tokens**: 621

**Response**:

> CastDoc converts text-based (born-digital) PDFs directly to editable Office formats without using OCR, making it faster and more accurate for non-scanned documents.
>
> RenderOCR is not described in the LDX hub documentation beyond the comparison that CastDoc differs by not using OCR for born-digital PDFs.

**Notes**: Same pattern as Run 1: RenderOCR's role is unstated

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.85s  ·  **Tokens**: 676

**Response**:

> LDX hub uses a credit-based billing system. Each credit costs $0.0001. Credit consumption varies depending on the service, AI engine, and data volume.

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 3.48s  ·  **Tokens**: 840

**Response**:

> You can sign up for free and receive an API key with 25,000 free credits.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 3.21s  ·  **Tokens**: 868

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 3.82s  ·  **Tokens**: 855

**Response**:

> You can retrieve the available OCR engines by sending a `GET` request to:
> `/renderocr/engines`
> This endpoint is public and does not require authentication.

**Notes**: Same as Run 1

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 3.38s  ·  **Tokens**: 906

**Response**:

> ExtractDoc pulls plain text from PDFs and Office files in reading order. It's used as a preprocessing step.
>
> StructFlow takes unstructured text and converts it into structured JSON.
>
> They can be chained: ExtractDoc can output JSONL that is compatible with StructFlow's `file_id` input for downstream AI processing.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 6.59s  ·  **Tokens**: 1260

**Response**:

> Use this flow:
>
> 1. RenderOCR: Convert the scanned contracts into editable Office files using OCR while preserving layout.
> 2. ExtractDoc: Extract plain text from the resulting Office files.
> 3. StructFlow: Convert the unstructured contract text into structured JSON, such as parties' names and dates.
>
> ExtractDoc can output JSONL, which is directly compatible with StructFlow's `file_id` input for downstream AI processing.

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 2.72s  ·  **Tokens**: 1104

**Response**:

> The possible job statuses are:
>
> * `queued`
> * `processing`
> * `completed`
> * `failed`

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ❌  ·  **Time**: 5.47s  ·  **Tokens**: 1330

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: **Hard failure.** Same KB as Run 1, same retrieval pipeline, but the retrieval surface for Q12 is unstable — no naive fact ties `StructFlow` + `completed` + partial failures together, so which loosely-related fact wins each run shifts the chatbot's grade. Run 1 happened to retrieve a generic `completed` description (graded ⚠️); Run 2 retrieved nothing usable (graded ❌).
