# naive_facts (generic prompt) — Run 1

- **Knowledge Base**: `naive_facts` (Q&A facts generated via the generic Stage 2 prompt (baseline))
- **Facts in KB**: 78
- **Run timestamp**: 2026-05-28 09:31 JST
- **Chatbot**: GPT-5.5 with shared system prompt (see [`../../prompts/chatbot_system.md`](../../prompts/chatbot_system.md))
- **Retrieval**: Hybrid Search, semantic 0.7 / keyword 0.3, Top K=3, High-quality

## Summary

| Grade | Count |
|---|---|
| ✅ Correct | 9 |
| ⚠️ Partial | 3 |
| ❌ Failure | 0 |
| **Accuracy (strict)** | **9/12 = 75%** |

## Per-question detail

### Q1. What does StructFlow do?

**Grade**: ✅  ·  **Time**: 4.18s  ·  **Tokens**: 505

**Response**:

> StructFlow converts unstructured text into structured JSON. It works with major AI engines, guarantees output structure, supports batch processing via JSONL files, and uses a parallel processing engine.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 4.48s  ·  **Tokens**: 583

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

**Notes**: Default value preserved (Gemini's verbatim-quoting bias compensates for the missing Rule 3)

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 4.29s  ·  **Tokens**: 650

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ⚠️  ·  **Time**: 2.38s  ·  **Tokens**: 613

**Response**:

> CastDoc converts text-based (born-digital) PDFs directly to editable Office formats without using OCR. It is faster and more accurate for non-scanned documents.
>
> RenderOCR is not described in the LDX hub documentation beyond the comparison that CastDoc does not use OCR.

**Notes**: Only CastDoc described; RenderOCR's primary role (scanned PDFs/images via OCR) is missing — the comparison fact *was* generated (`"How does CastDoc differ from RenderOCR?"`) but its answer is CastDoc-centric, and the RenderOCR primary-role fact has a Rule 5 violation (no `RenderOCR` token in its keywords)

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.83s  ·  **Tokens**: 709

**Response**:

> LDX hub usage is billed in credits. Each credit costs $0.0001.
>
> Credit consumption varies depending on the service, AI engine, and data volume.

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 4.62s  ·  **Tokens**: 834

**Response**:

> You can sign up for free and receive an API key with 25,000 free credits.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 3.63s  ·  **Tokens**: 823

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 3.44s  ·  **Tokens**: 804

**Response**:

> You can retrieve the available OCR engines by sending a `GET` request to:
> `/renderocr/engines`
> This endpoint is public and does not require authentication.

**Notes**: Endpoint only, no engine names

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 4.96s  ·  **Tokens**: 946

**Response**:

> ExtractDoc extracts plain text from PDFs and Office files, typically as a preprocessing step.
>
> StructFlow converts unstructured text into structured JSON using AI engines.
>
> They can be chained: ExtractDoc can output JSONL that is compatible with StructFlow's `file_id` input for downstream processing.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 7.21s  ·  **Tokens**: 1287

**Response**:

> Use a pipeline:
>
> 1. RenderOCR: convert the scanned PDFs/images into editable Office files while preserving layout.
> 2. ExtractDoc: extract plain text from the converted Office files.
> 3. StructFlow: convert the extracted unstructured text into structured JSON, e.g. parties' names and dates.
>
> ExtractDoc can output JSONL, which is compatible with StructFlow's `file_id` input for downstream AI processing.
>
> This information is not in the LDX hub documentation: Japanese-specific OCR support details.

**Notes**: Full chain plus honest note about Japanese-specific support

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 2.69s  ·  **Tokens**: 1116

**Response**:

> The possible job statuses are:
>
> * `queued`
> * `processing`
> * `completed`
> * `failed`
>
> Recommended polling interval: 1–5 seconds.

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ⚠️  ·  **Time**: 5.44s  ·  **Tokens**: 1385

**Response**:

> For a StructFlow job, `completed` means the job has finished and its results are available via:
> `GET /structflow/jobs/{job_id}`
>
> If the job was submitted with a `file_id`, the response will contain an `output_file_id`, and you must download the JSONL results from:
> `GET /files/{output_file_id}/content`

**Notes**: Describes how to retrieve results — but **misses the partial-failure warning** (`summary.failed_count`, `results[].status`). This is the Rule 4 failure: the warning fact was never generated because the prompt didn't ask for service-scoped variants
