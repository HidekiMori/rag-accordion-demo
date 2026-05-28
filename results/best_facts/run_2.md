# best_facts (retrieval-aware prompt) — Run 2

- **Knowledge Base**: `best_facts` (Q&A facts generated via the retrieval-aware Stage 2 prompt)
- **Facts in KB**: 82
- **Run timestamp**: 2026-05-28 09:19 JST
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

**Grade**: ✅  ·  **Time**: 2.68s  ·  **Tokens**: 561

**Response**:

> StructFlow extracts structured JSON from unstructured text, such as medical records, contracts, or reviews. You define the output using an `example_output` object and a `system_prompt`, then submit inline `inputs` or a pre-uploaded JSONL `file_id`. It returns clean, validated JSON and guarantees the output structure using Structured Outputs technology.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 1.73s  ·  **Tokens**: 584

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 2.76s  ·  **Tokens**: 760

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ✅  ·  **Time**: 5.5s  ·  **Tokens**: 759

**Response**:

> RenderOCR converts scanned PDFs and image files into editable Office documents (DOCX, XLSX, PPTX) using OCR while preserving layout.
>
> CastDoc converts text-based (born-digital) PDFs directly into editable Word, Excel, or PowerPoint formats without OCR, making it faster and more accurate for digital PDFs.

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 3.68s  ·  **Tokens**: 785

**Response**:

> Usage is billed in credits. Each credit costs $0.0001.
>
> Credit consumption varies depending on the service, AI engine, and data volume used. New signups receive 25,000 free credits with no credit card required.

**Notes**: Extra detail (25,000 credits) volunteered

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 5.61s  ·  **Tokens**: 930

**Response**:

> You can sign up for free and instantly receive 25,000 credits, with no credit card required.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 3.32s  ·  **Tokens**: 955

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 2.11s  ·  **Tokens**: 908

**Response**:

> You can list the available OCR engines by sending a `GET` request to `/renderocr/engines`.
>
> This is a public endpoint and does not require authentication.

**Notes**: No engine names provided

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 2.75s  ·  **Tokens**: 994

**Response**:

> ExtractDoc pulls plain text from documents in reading order. It's mainly used as a preprocessing step and does not require AI billing, language settings, or parameter tuning.
>
> StructFlow takes unstructured text, applies your schema and instructions, and returns clean, validated JSON using Structured Outputs technology.
>
> You can chain them: ExtractDoc can output text as JSONL, which is directly compatible with StructFlow's `file_id` input.

**Notes**: Chaining explicitly mentioned

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 9.81s  ·  **Tokens**: 1447

**Response**:

> Use RenderOCR first, then StructFlow.
>
> Rough flow:
>
> 1. RenderOCR: Convert the scanned contract PDFs/images into editable Office files using OCR.
> 2. ExtractDoc: Pull plain text from the converted documents in reading order.
> 3. StructFlow: Convert that unstructured contract text into structured JSON, with fields like parties' names and dates.

**Notes**: Full 3-service chain

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 3.72s  ·  **Tokens**: 1265

**Response**:

> The possible job statuses are:
>
> * `queued`: job accepted and waiting to be processed
> * `processing`: job is currently being processed
> * `completed`: job finished successfully
> * `failed`: job failed before processing started

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ✅  ·  **Time**: 4.32s  ·  **Tokens**: 1414

**Response**:

> For a StructFlow job, `completed` means the job has finished, but it does not guarantee that every individual record succeeded.
>
> Always check:
>
> * `summary.failed_count`
> * each item's `status` in `results[]`
>
> to detect any partial failures.

**Notes**: Partial-failure warning correctly scoped to StructFlow
