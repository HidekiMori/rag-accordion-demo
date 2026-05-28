# best_facts (retrieval-aware prompt) — Run 3

- **Knowledge Base**: `best_facts` (Q&A facts generated via the retrieval-aware Stage 2 prompt)
- **Facts in KB**: 82
- **Run timestamp**: 2026-05-28 09:20 JST
- **Chatbot**: GPT-5.5 with shared system prompt (see [`../../prompts/chatbot_system.md`](../../prompts/chatbot_system.md))
- **Retrieval**: Hybrid Search, semantic 0.7 / keyword 0.3, Top K=3, High-quality

## Summary

| Grade | Count |
|---|---|
| ✅ Correct | 11 |
| ⚠️ Partial | 1 |
| ❌ Failure | 0 |
| **Accuracy (strict)** | **11/12 = 92%** |

## Per-question detail

### Q1. What does StructFlow do?

**Grade**: ✅  ·  **Time**: 4.38s  ·  **Tokens**: 546

**Response**:

> StructFlow extracts structured JSON from unstructured text, such as medical records, contracts, or reviews. You define the output using an `example_output` object and a `system_prompt`, and StructFlow returns clean, validated JSON with a guaranteed output structure using Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 2.05s  ·  **Tokens**: 569

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 4.22s  ·  **Tokens**: 740

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 6.93s  ·  **Tokens**: 702

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents (DOCX, XLSX, PPTX) using OCR while preserving layout.
>
> CastDoc converts text-based, born-digital PDFs directly into Word, Excel, or PowerPoint formats without OCR, making it faster and more accurate for digital sources.

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 4.64s  ·  **Tokens**: 734

**Response**:

> Usage is billed in credits. Each credit costs $0.0001.
>
> Credit consumption varies depending on the service, AI engine, and data volume used. When you sign up for free, you receive 25,000 credits with no credit card required.

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 6.48s  ·  **Tokens**: 959

**Response**:

> You can sign up for free and instantly receive 25,000 credits with no credit card required.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 5.02s  ·  **Tokens**: 973

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 3.36s  ·  **Tokens**: 950

**Response**:

> You can list the available OCR engines by sending a `GET` request to `/renderocr/engines`.
>
> This endpoint is public and does not require authentication.

**Notes**: No engine names provided

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 3.8s  ·  **Tokens**: 972

**Response**:

> ExtractDoc pulls plain text from documents in reading order. It's mainly used as a preprocessing step for downstream AI pipelines like StructFlow.
>
> StructFlow takes unstructured text, applies your schema and instructions, and returns clean, validated JSON with a guaranteed structure.
>
> You can chain them: ExtractDoc outputs text as JSONL, which is compatible with StructFlow's `file_id` input.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 7.74s  ·  **Tokens**: 1355

**Response**:

> Use a combination of:
>
> * RenderOCR — convert the scanned contract PDFs/images into editable Office files using OCR.
> * ExtractDoc — pull plain text from the converted documents in reading order.
> * StructFlow — convert the unstructured contract text into structured JSON, such as parties' names and dates.
>
> Rough flow: scanned contracts → RenderOCR → editable document → ExtractDoc → plain text → StructFlow → structured JSON.

**Notes**: Full chain plus arrow-diagram

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 2.57s  ·  **Tokens**: 1255

**Response**:

> The possible job statuses are:
>
> * `queued`: job accepted and waiting to be processed
> * `processing`: job is currently being processed
> * `completed`: job finished successfully
> * `failed`: job failed before processing started

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 5.47s  ·  **Tokens**: 1396

**Response**:

> For a StructFlow job, `completed` means the job has finished, but it does not guarantee every individual record succeeded.
>
> You should still check:
>
> * `summary.failed_count`
> * each item's `status` in `results[]`
>
> to detect any partial failures.
