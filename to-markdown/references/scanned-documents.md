# Scanned documents

Use this fallback for image-only PDFs and screenshots containing text. It stays local by using Poppler and Tesseract.

## Detect a scan

Check both text extraction and fonts. Use only inputs you have permission to process.

```bash
pdftotext input.pdf - | sed '/^[[:space:]]*$/d' | head
pdffonts input.pdf
```

Treat the PDF as scanned when extracted text is empty or clearly incomplete and the pages are primarily images. Mixed PDFs may need OCR only on selected pages.

## OCR workflow

1. Create a private temporary directory in a Bash session.

   ```bash
   work_dir=$(mktemp -d) || exit 1
   trap 'rm -rf -- "$work_dir"' EXIT
   ```

2. Render at 300 DPI by default. Try 200 DPI for very large documents if the text remains legible.

   ```bash
   pdftoppm -r 300 -png input.pdf "$work_dir/page"
   ```

3. Run Tesseract page by page using the document's actual language. Confirm installed languages with `tesseract --list-langs`.

   ```bash
   for page_image in "$work_dir"/page-*.png; do
       tesseract "$page_image" "${page_image%.png}" -l eng || exit 1
   done
   ```

4. Assemble pages in numeric order. Keep the page comments when traceability matters. The example uses Bash's no-clobber setting to protect an existing output file.

   ```bash
   (
       set -eC
       for page_text in "$work_dir"/page-*.txt; do
           printf '<!-- %s -->\n\n' "$(basename "$page_text" .txt)"
           cat "$page_text"
           printf '\n\n'
       done > output.md
   )
   ```
5. Rebuild paragraphs and headings mechanically. Do not modernize spelling, rewrite sentences, or invent missing text.
6. Compare numbers, proper nouns, references, tables, and at least a sample of every page type against the rendered pages.

## Mixed and complex pages

- For a born-digital PDF with a few scanned pages, use MarkItDown for the main document and OCR only the missing pages.
- Tables, multi-column layouts, handwriting, equations, and poor scans require visual inspection; Tesseract output alone is not sufficient evidence.
- If OCR remains uncertain, preserve the uncertain token in brackets or flag the page for human review rather than guessing.

## Privacy

The local Tesseract fallback does not upload the document. Do not substitute an external OCR API without explicit authorization.
