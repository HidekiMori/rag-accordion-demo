# naive_facts (generic prompt) — Run 3

- **Knowledge Base**: `naive_facts` (Q&A facts generated via the generic Stage 2 prompt (baseline))
- **Facts in KB**: 78
- **Run timestamp**: 2026-05-28 09:36 JST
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

**Grade**: ✅  ·  **Time**: 2.25s  ·  **Tokens**: 505

**Response**:

> StructFlow converts unstructured text into structured JSON. It works with major AI engines, guarantees output structure, supports batch processing via JSONL files, and uses a parallel processing engine.

### Q2. What is the default value of `max_revisions` in RefineLoop?

**Grade**: ✅  ·  **Time**: 2.55s  ·  **Tokens**: 569

**Response**:

> The default value of `max_revisions` in RefineLoop is `6`.

### Q3. Who is the founder of LDX hub?

**Grade**: ✅  ·  **Time**: 3.78s  ·  **Tokens**: 614

**Response**:

> This information is not in the LDX hub documentation.

### Q4. What's the difference between RenderOCR and CastDoc?

**Grade**: ⚠️  ·  **Time**: 2.59s  ·  **Tokens**: 591

**Response**:

> CastDoc converts text-based (born-digital) PDFs directly to editable Office formats without using OCR, making it faster and more accurate for non-scanned documents.

**Notes**: Only CastDoc; RenderOCR not mentioned at all this run

### Q5. How much does it cost?

**Grade**: ✅  ·  **Time**: 2.79s  ·  **Tokens**: 675

**Response**:

> Usage is billed in credits. Each credit costs `$0.0001`.
>
> Credit consumption varies depending on the service, AI engine, and data volume.

### Q6. Is LDX hub free?

**Grade**: ✅  ·  **Time**: 3.65s  ·  **Tokens**: 823

**Response**:

> You can sign up for free and receive 25,000 free credits with your API key.

### Q7. Can I use LDX hub with Slack?

**Grade**: ✅  ·  **Time**: 3.32s  ·  **Tokens**: 823

**Response**:

> This information is not in the LDX hub documentation.

### Q8. What engines are available for OCR?

**Grade**: ⚠️  ·  **Time**: 2.97s  ·  **Tokens**: 751

**Response**:

> You can retrieve the list of available OCR engines by sending a `GET` request to `/renderocr/engines`. This endpoint is public and does not require authentication.

**Notes**: Same as runs 1-2

### Q9. wuts the diff btwn extractdoc n structflow lol

**Grade**: ✅  ·  **Time**: 3.92s  ·  **Tokens**: 880

**Response**:

> ExtractDoc extracts plain text from PDFs and Office files in reading order. It's typically used as a preprocessing step.
>
> StructFlow converts unstructured text into structured JSON using AI engines, with guaranteed output structure and batch processing support.
>
> They can be chained: ExtractDoc can output JSONL, which is compatible with StructFlow's `file_id` input for downstream processing.

### Q10. I have a bunch of scanned Japanese contracts and I want to extract the parties' names and dates. What service should I use, and roughly what's the flow?

**Grade**: ✅  ·  **Time**: 5.94s  ·  **Tokens**: 1239

**Response**:

> Use this flow:
>
> 1. RenderOCR: Convert the scanned contracts into editable Office files using OCR.
>    * Inputs: PDF, TIFF, JPEG, PNG, BMP
>    * Outputs: DOCX, XLSX, or PPTX
> 2. ExtractDoc: Extract plain text from the converted Office files.
> 3. StructFlow: Convert the extracted unstructured text into structured JSON, such as parties' names and dates.
>
> For batching, ExtractDoc can output JSONL, which is compatible with StructFlow's `file_id` input.

**Notes**: Most detailed flow of any run, including supported input/output formats

### Q11. What are the possible job statuses?

**Grade**: ✅  ·  **Time**: 2.34s  ·  **Tokens**: 1103

**Response**:

> The possible job statuses are:
>
> * `queued`
> * `processing`
> * `completed`
> * `failed`

### Q12. What does `completed` mean in the context of a StructFlow job?

**Grade**: ❌  ·  **Time**: 5.15s  ·  **Tokens**: 1369

**Response**:

> This information is not in the LDX hub documentation.

**Notes**: Same hard failure as Run 2
