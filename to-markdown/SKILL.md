---
name: to-markdown
description: >
  Convert local documents and structured files into clean Markdown with Microsoft
  MarkItDown. Use for Word, PowerPoint, Excel, PDF, HTML, EPUB, email, CSV, JSON,
  XML, ZIP, and similar file-to-Markdown requests. Route scanned or image-only
  documents through the local OCR fallback. Do not use for Markdown-to-PDF or for
  audio/video transcription.
license: MIT
metadata:
  version: 1.0.0
  author: Chad Cribbins
---

# To Markdown

Use Microsoft MarkItDown to convert supported local files. Preserve the source's words and structure. Flag any missing or uncertain text.

## Requirements

Use the `markitdown` executable on your PATH. Check for an existing installation with `markitdown --help`. To install the document converters in an isolated environment with uv, run

```bash
uv tool install 'markitdown[pptx,docx,xlsx,xls,pdf,outlook]'
```

For scanned pages, install Poppler utilities, Tesseract and the language packs for the document.

MarkItDown extracts content for text analysis. Use document-specific tools when visual fidelity, tracked changes, comments, slide layout or formulas must be preserved.

## Workflow

1. Inspect the input with `file` and confirm the requested output path.
2. For PDFs, determine whether the file contains usable embedded text. If it is scanned or image-only, read [references/scanned-documents.md](references/scanned-documents.md) and use the local OCR path.
3. Refuse to overwrite an existing output unless the user explicitly requested replacement. Otherwise, write beside the source with the same stem and `.md` extension.
4. Run the converter on the local source file.

   ```bash
   markitdown input.docx -o output.md
   ```

5. Check the result against the source.
   - output exists and is non-empty
   - opening and closing content are present
   - heading order, tables, lists, links, and sheet/slide order are plausible
   - numbers, names, and references have not been silently changed
   - GitHub-Flavored Markdown parses cleanly when that is the target
6. Report the output path, converter version, validation performed, and any limitations or uncertain text.

## Format routing

| Input | Default route | Important limitation |
| --- | --- | --- |
| DOCX | MarkItDown | Uses Mammoth and preserves semantic structure where possible, not Word layout or review metadata |
| PPTX | MarkItDown | Extracts slide content; it does not reproduce slide design |
| XLSX/XLS | MarkItDown | Produces Markdown tables; verify sheet order, formulas, and large-table truncation |
| Born-digital PDF | MarkItDown | Reading order and complex layouts still require inspection |
| Scanned PDF or text image | Local Tesseract fallback | MarkItDown's installed local path does not provide reliable OCR |
| HTML, EPUB, CSV, JSON, XML, ZIP, email | MarkItDown | Inspect nested/archived content and generated headings |
| Audio or video | `video-transcription` skill | Confirm permission before using an external transcription provider |
| Markdown to PDF | `markdown-to-pdf` skill | Reverse conversion; outside this skill |

## Validation guidance

- DOCX: compare heading/table counts against a Pandoc parse when content loss would matter.
- PDF: compare against `pdftotext` and visually inspect suspect pages.
- PPTX: confirm every slide appears in order and speaker notes are handled as expected.
- XLSX/XLS: confirm every intended sheet and table appears; spot-check formulas and dates.
- Archives: inspect the member list before conversion and ensure no unexpected nested files were processed.

Do not treat a successful exit code as proof of a faithful conversion.

## Safety and privacy

- Prefer local file paths. MarkItDown can fetch URIs with the privileges of the current process.
- Do not pass untrusted or user-controlled URLs, private-network targets, loopback addresses, or metadata-service addresses to the CLI.
- Do not enable Azure or third-party plugins without explicit authorization and a documented data-handling decision.
- Never guess illegible OCR text. Mark uncertainty or request human review.

## Canonical sources

- Microsoft MarkItDown: <https://github.com/microsoft/markitdown>
