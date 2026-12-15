# Document Desk

**Open:** [GitHub Pages](https://shahal806.github.io/document-desk/) · [Hugging Face Space](https://huggingface.co/spaces/sharah/document-desk)

The app runs in your browser; nothing you enter is uploaded.

Find the exact passage in a manual or notes without uploading the document. The app shows matching quotations and source line numbers instead of composing an answer.

## Run it

Download `index.html` and open it in a modern browser. No install, server, model, or account is required. Start with **Load sample manual**, then select **Search**. Or paste your own text, or open a UTF-8 TXT or Markdown file up to 200 KB (100,000 characters max).

Try **memory card** for a citation. Try **Bluetooth pairing** for a no-match example.

The search matches key words within one passage. Short phrases work best; synonyms may not match, and matching words do not prove a passage answers a question. It does not read PDFs as files or save your document. To use a PDF, copy the relevant text into the box; citations then refer to lines in your paste, not PDF page numbers.

## Check it

Run `node --test tests.cjs` with Node.js 20 or later. No dependencies to install.
