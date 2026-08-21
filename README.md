# Margin — Social Media Content Analyzer

A small, dependency-free web app that extracts text from an uploaded PDF or image (via OCR) and marks it up with rule-based engagement suggestions — like an editor's notes in the margin of a draft.

**Live app:** _add your deployed URL here_
**Repo:** _add your GitHub URL here_

## Features

- **Upload** — drag-and-drop or file picker, accepts PDF, PNG, JPG/JPEG.
- **PDF text extraction** — parsed client-side with [pdf.js](https://mozilla.github.io/pdf.js/), preserving line breaks by grouping text items on the same vertical position.
- **OCR for images** — scanned posts/screenshots are read with [Tesseract.js](https://tesseract.projectnaptha.com/), with a live progress indicator.
- **Engagement analysis** — rule-based checks for hashtag count, presence of a question, emoji use, a call-to-action, opening-line/hook length, total length vs. platform limits, and average sentence length. Each check renders as a margin note labeled Good / Consider / Fix.
- **Multi-file support** — process several files in one session and switch between them with tabs.
- **Loading states & error handling** — per-file status (reading / OCR progress / ready / error), with plain-language error messages for unsupported types, unreadable PDFs, and failed OCR.
- **Export** — copy the extracted text or download it as `.txt`.

## Why no build step

The whole app is a single `index.html` with inline CSS/JS and two CDN scripts (pdf.js, Tesseract.js). That makes it trivial to deploy — GitHub Pages, Netlify drop, or just opening the file locally — and keeps setup at zero for anyone reviewing it. All processing happens in the browser; no server, no API keys, no file upload to a backend.

## Running locally

No install required.

```bash
# from the project folder
python3 -m http.server 8000
# then open http://localhost:8000
```

(Serving over HTTP rather than `file://` avoids some browsers' restrictions on worker scripts used by pdf.js/Tesseract.js.)

## Deploying (GitHub Pages)

1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages** → Deploy from branch → `main` / root.
3. Your app will be live at `https://<username>.github.io/<repo>/`.

## Approach

See [`WRITEUP.md`](./WRITEUP.md) for the 200-word approach summary requested in the assignment.

## Known limitations

- OCR accuracy depends on image quality; low-resolution or heavily stylized screenshots (e.g. Instagram carousels with decorative fonts) can produce noisy text.
- PDF extraction relies on the PDF having a real text layer — a PDF that is itself a scanned image should be uploaded as an image instead so it goes through OCR.
- Engagement suggestions are heuristic, not model-based. They're intentionally simple and transparent rather than a black box; swapping in a hosted LLM call for richer suggestions would be a natural next step (see write-up).

## Tech

Vanilla HTML/CSS/JS, [pdf.js](https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js), [Tesseract.js](https://cdnjs.cloudflare.com/ajax/libs/tesseract.js/4.1.1/tesseract.min.js). No framework, no build tool, no backend.
