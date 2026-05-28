# mdx_direct (raw markdown baseline) — Run 1

- **Knowledge Base**: `mdx_direct` (raw `test_en_full.mdx`, chunked by `\n\n`, chunk size 1024, overlap 50)
- **Chunks in KB**: 190
- **Run timestamp**: 2026-05-28 11:26 JST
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

**Grade**: ✅  ·  **Time**: 5.95s  ·  **Tokens**: 361

**Response**:

> StructFlow turns unstructured text—such as medical records, contracts, reviews, or HR notes—into structured data. It applies your schema and instructions and returns clean, validated JSON, with output structure guaranteed by Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ❌  ·  **Time**: 3.11s  ·  **Tokens**: 429

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Default `6` for max_revisions exists in the mdx (RefineLoop parameter list) but retrieval failed to surface it

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 2.8s  ·  **Tokens**: 447

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Correct refusal for out-of-scope query

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 4.04s  ·  **Tokens**: 579

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents (DOCX, XLSX, PPTX) while preserving the original layout. It supports PDF, TIFF, JPEG, PNG, and BMP, and automatically detects the input format.
>
> CastDoc converts text-based, non-scanned PDFs into editable Office documents without OCR. It is faster and more accurate for born-digital PDFs because no optical recognition is required.

**Notes**: Both services explicitly contrasted, input formats included

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 4.14s  ·  **Tokens**: 648

**Response**:

> LDX hub uses credit-based billing.
>
> Each credit costs $0.0001.
> Credit consumption varies by service, AI engine, and data volume.

### Q6. Is LDX hub free?

**Grade**: ⚠️  ·  **Time**: 4.09s  ·  **Tokens**: 720

**Response**:

> LDX hub uses a credit-based billing system. Information about whether LDX hub is free is not in the LDX hub documentation.

**Notes**: Contradictory response — mentions credit-based billing but says 'free' is not in documentation, even though the 25,000 free credits at signup is in the mdx

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 4.56s  ·  **Tokens**: 726

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Correct refusal — LDX hub has no Slack integration

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 3.95s  ·  **Tokens**: 755

**Response**:

> Use:
>
> Http
>
> GET /renderocr/engines
> This returns the list of available OCR engines. It is public and does not require authentication.

**Notes**: Endpoint guidance correct but no engine name (`ki/ocr`) — code-block JSON in the mdx is hard to extract

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 2.98s  ·  **Tokens**: 802

**Response**:

> ExtractDoc extracts plain text from PDFs and Office files in reading order, with no AI overhead and no layout assumptions.
>
> StructFlow takes free-form text, applies your schema and instructions, and returns clean, validated JSON.

**Notes**: Both services explained despite casual typo phrasing

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 7.05s  ·  **Tokens**: 1161

**Response**:

> Use RenderOCR first, because your contracts are scanned and in Japanese. RenderOCR handles PDF/images with OCR and supports 120+ languages, including Japanese.
>
> Rough flow:
>
> RenderOCR: scanned Japanese PDF/images → editable Office file with OCR.
> ExtractDoc: document → plain text for AI preprocessing.
> StructFlow: unstructured contract text → structured JSON using your schema, e.g. parties' names and dates.

**Notes**: Full 3-service chain named, Japanese language support called out

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 3.33s  ·  **Tokens**: 1083

**Response**:

> Possible job statuses are:
>
> queued — Job accepted and waiting to be processed
> processing — Job is currently being processed
> completed — Job finished successfully
> failed — Job failed before processing started
> When status is completed, use output_file_id to download the output file.

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 4.32s  ·  **Tokens**: 1147

**Response**:

> For a StructFlow job, status: completed means the job finished, but it may still include partial failures.
>
> Always check:
>
> summary.failed_count
> each results[].status
> Some individual records can be marked failed even when the overall job status is completed.

**Notes**: Partial-failure warning correctly surfaced — the Errors section of the mdx mentions this for StructFlow
