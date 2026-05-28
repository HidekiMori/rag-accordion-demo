# mdx_direct (raw markdown baseline) — Run 3

- **Knowledge Base**: `mdx_direct` (raw `test_en_full.mdx`, chunked by `\n\n`, chunk size 1024, overlap 50)
- **Chunks in KB**: 190
- **Run timestamp**: 2026-05-28 11:30 JST
- **Chatbot**: GPT-5.5 with shared system prompt (see [`../../prompts/chatbot_system.md`](../../prompts/chatbot_system.md))
- **Retrieval**: Hybrid Search, semantic 0.7 / keyword 0.3, Top K=3, High-quality

## Summary

| Grade | Count |
|---|---|
| ✅ Correct | 8 |
| ⚠️ Partial | 3 |
| ❌ Failure | 1 |
| **Accuracy (strict)** | **8/12 = 67%** |

## Per-question detail

### Q1. What does StructFlow do?

**Grade**: ✅  ·  **Time**: 2.54s  ·  **Tokens**: 366

**Response**:

> StructFlow turns unstructured text—such as medical records, contracts, reviews, or HR notes—into structured data. It applies your schema and instructions and returns clean, validated JSON at scale, in parallel, with guaranteed output structure using Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ❌  ·  **Time**: 3.17s  ·  **Tokens**: 434

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Same retrieval failure

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 2.68s  ·  **Tokens**: 486

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 3.35s  ·  **Tokens**: 550

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents using OCR while preserving the original layout.
>
> CastDoc converts text-based, non-scanned PDFs into editable Office documents without OCR, making it faster and more accurate for born-digital PDFs.

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.72s  ·  **Tokens**: 645

**Response**:

> LDX hub uses credit-based billing.
>
> Each credit costs $0.0001
> Credit usage depends on the service, AI engine, and data volume processed
> See the pricing page for details: https://gw.portal.ldxhub.io/credits-and-pricing

### Q6. Is LDX hub free?

**Grade**: ⚠️  ·  **Time**: 4.21s  ·  **Tokens**: 776

**Response**:

> LDX hub uses a credit-based billing system. Credits are consumed based on the engine you choose and the volume of data processed.
>
> This information is not in the LDX hub documentation.

**Notes**: Contradictory — explains billing then says 'not in documentation'

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 4.16s  ·  **Tokens**: 741

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 3.7s  ·  **Tokens**: 823

**Response**:

> Use:
>
> Http
>
> GET /renderocr/engines
> This endpoint returns the list of available OCR engines. It is public and does not require authentication.

**Notes**: Endpoint only, no engine name

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 2.35s  ·  **Tokens**: 804

**Response**:

> ExtractDoc extracts plain text from PDFs and Office files in reading order, with no AI overhead and no layout assumptions.
>
> StructFlow takes free-form text, applies your schema and instructions, and returns clean, validated JSON.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ⚠️  ·  **Time**: 9.6s  ·  **Tokens**: 1334

**Response**:

> Use RenderOCR + StructFlow.
>
> Rough flow:
>
> Send the scanned Japanese contracts to RenderOCR
> Input can be PDF, TIFF, JPEG, PNG, or BMP
> OCR supports 120+ languages, including Japanese
> Output can be DOCX, XLSX, or PPTX
> Get the extracted/editable text from the OCR result.
> Send the text to StructFlow
> Use it to convert unstructured contract text into structured JSON, such as parties' names and dates.

**Notes**: Only RenderOCR + StructFlow named (2-service chain) — ExtractDoc is implied as 'get the extracted text' but not named as a distinct service

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 4.08s  ·  **Tokens**: 1190

**Response**:

> Possible job statuses are:
>
> Status	Description
> queued	Job accepted and waiting to be processed
> processing	Job is currently being processed
> completed	Job finished successfully
> failed	Job failed before processing started
> Note: Some jobs may have status: failed with a top-level error object. StructFlow jobs may also have status: completed while individual records failed, so check summary.failed_count and results[].status.

**Notes**: Table format + StructFlow partial-failure note bonus

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 4.18s  ·  **Tokens**: 1232

**Response**:

> For a StructFlow job, status: completed means the job finished, but it may still include partial failures.
>
> Always check:
>
> summary.failed_count
> each results[].status
> Some individual records may be marked failed even when the overall job status is completed.
