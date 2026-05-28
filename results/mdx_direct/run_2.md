# mdx_direct (raw markdown baseline) — Run 2

- **Knowledge Base**: `mdx_direct` (raw `test_en_full.mdx`, chunked by `\n\n`, chunk size 1024, overlap 50)
- **Chunks in KB**: 190
- **Run timestamp**: 2026-05-28 11:28 JST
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

**Grade**: ✅  ·  **Time**: 2.73s  ·  **Tokens**: 366

**Response**:

> StructFlow turns unstructured text—such as medical records, contracts, reviews, and HR notes—into structured data. It applies your schema and instructions and returns clean, validated JSON at scale, in parallel, with output structure guaranteed by Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ❌  ·  **Time**: 3.23s  ·  **Tokens**: 444

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Same retrieval failure as Run 1

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 3.11s  ·  **Tokens**: 480

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 3.52s  ·  **Tokens**: 592

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents using OCR while preserving layout. Supported inputs: PDF, TIFF, JPEG, PNG, BMP.
>
> CastDoc converts text-based (non-scanned) PDFs directly into editable Office documents without OCR. It is faster and more accurate for born-digital PDFs.

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.71s  ·  **Tokens**: 624

**Response**:

> LDX hub uses credit-based billing.
>
> 1 credit costs $0.0001
> Credits are consumed based on the service, AI engine, and volume of data processed
> See LDX hub Pricing for specific service details.

### Q6. Is LDX hub free?

**Grade**: ⚠️  ·  **Time**: 3.37s  ·  **Tokens**: 721

**Response**:

> LDX hub uses credit-based billing. Credits are consumed based on the engine you choose and the volume of data processed.

**Notes**: Does not actually answer 'is it free' — explains billing but omits the 25,000 free credits at signup

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 4.66s  ·  **Tokens**: 748

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 4.57s  ·  **Tokens**: 752

**Response**:

> Use:
>
> GET /renderocr/engines
>
> This returns the list of available OCR engines. It is public and does not require authentication.

**Notes**: Endpoint only, no engine name

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 2.5s  ·  **Tokens**: 787

**Response**:

> ExtractDoc pulls plain text from PDFs and Office files in reading order, with no AI overhead and no layout assumptions.
>
> StructFlow takes free-form text, applies your schema and instructions, and returns clean, validated JSON.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 9.7s  ·  **Tokens**: 1276

**Response**:

> Use a combination of:
>
> RenderOCR — for the scanned Japanese contracts
> Converts PDF/images to editable Office files using OCR
> Supports Japanese
> Supported inputs include PDF, TIFF, JPEG, PNG, BMP
> ExtractDoc — to extract plain text from the processed documents for AI preprocessing
> StructFlow — to turn the unstructured contract text into structured JSON, e.g. parties' names and dates
> Rough flow:
>
> scanned contract → RenderOCR → editable Office file → ExtractDoc → plain text → StructFlow → JSON with parties and dates

**Notes**: Full 3-service chain with detailed step-by-step pipeline

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 4.1s  ·  **Tokens**: 1148

**Response**:

> Possible job statuses are:
>
> queued — Job accepted and waiting to be processed
> processing — Job is currently being processed
> completed — Job finished successfully
> failed — Job failed before processing started
> When status is completed, use output_file_id to download the refined XLIFF. Jobs may also return status: failed with a top-level error object. For StructFlow, a job can be completed while some records failed, so check summary.failed_count and each results[].status.

**Notes**: Bonus: StructFlow partial-failure warning included in the same response

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 4.77s  ·  **Tokens**: 1245

**Response**:

> For a StructFlow job, status: completed means the job finished, but it may still include partial failures.
>
> Always check:
>
> summary.failed_count
> each results[].status
> Some individual records can be marked failed even when the overall job status is completed.
