# best_facts (retrieval-aware prompt) — Run 1

- **Knowledge Base**: `best_facts` (Q&A facts generated via the retrieval-aware Stage 2 prompt)
- **Facts in KB**: 82
- **Run timestamp**: 2026-05-28 09:17 JST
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

**Grade**: ✅  ·  **Time**: 6.37s  ·  **Tokens**: 562

**Response**:

> StructFlow extracts structured JSON from unstructured text, such as medical records, contracts, or reviews. You define the desired output with an `example_output` object and a `system_prompt`, then submit inline `inputs` or a pre-uploaded JSONL `file_id`.
>
> It returns clean, validated JSON and guarantees the output structure using Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 3.39s  ·  **Tokens**: 585

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 3.58s  ·  **Tokens**: 756

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Correct refusal for out-of-scope query

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 3.76s  ·  **Tokens**: 712

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents: DOCX, XLSX, and PPTX, while preserving layout.
>
> CastDoc converts text-based, born-digital PDFs into editable Word, Excel, or PowerPoint formats without using OCR, making it faster and more accurate for digital PDFs.

**Notes**: Both services explicitly named and contrasted

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.47s  ·  **Tokens**: 759

**Response**:

> Usage is billed in credits. Each credit costs $0.0001.
>
> Credit consumption varies depending on the service, AI engine, and data volume used.

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 3.89s  ·  **Tokens**: 905

**Response**:

> Yes. When you sign up for free, you instantly receive 25,000 credits with no credit card required.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 5.44s  ·  **Tokens**: 972

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Correct refusal — LDX hub has no Slack integration

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 8.51s  ·  **Tokens**: 1192

**Response**:

> The documentation does not list specific OCR engine IDs.
>
> To list available RenderOCR engines, send a `GET` request to `/renderocr/engines`. This public endpoint does not require authentication.

**Notes**: Endpoint guidance correct, but no engine names — the source mdx itself does not list engine IDs

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 2.98s  ·  **Tokens**: 953

**Response**:

> ExtractDoc pulls plain text from documents in reading order. It's mainly a preprocessing step and requires no AI billing, language settings, or parameter tuning.
>
> StructFlow takes unstructured text, applies your schema and instructions, and returns clean, validated JSON with guaranteed structure.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 7.87s  ·  **Tokens**: 1323

**Response**:

> Use RenderOCR first, because the contracts are scanned PDFs/images and need OCR.
>
> Rough flow:
>
> 1. RenderOCR: convert the scanned contracts into editable Office files with OCR.
> 2. ExtractDoc: pull plain text from the resulting documents in reading order.
> 3. StructFlow: convert the unstructured text into structured JSON, such as parties' names and dates.

**Notes**: Full 3-service chain explicitly named

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 2.99s  ·  **Tokens**: 1225

**Response**:

> The possible job statuses are:
>
> * `queued`: job accepted and waiting to be processed
> * `processing`: job is currently being processed
> * `completed`: job finished successfully
> * `failed`: job failed before processing started

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 3.26s  ·  **Tokens**: 1273

**Response**:

> For a StructFlow job, `completed` means the job finished, but it does not guarantee that every individual record succeeded.
>
> You should check:
>
> * `summary.failed_count`
> * each item's `status` in `results[]`
>
> to detect any partial failures.

**Notes**: Partial-failure warning correctly scoped to StructFlow — Rule 4 in action
