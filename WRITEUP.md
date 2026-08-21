# Approach

I built this as a single static page rather than a client/server app, since PDF parsing, OCR, and analysis can all run in the browser. That removes hosting cost, API keys, and upload latency, which mattered given the 8-hour scope.

For extraction, I used pdf.js for PDFs, grouping text items by vertical position to roughly reconstruct line breaks (plain concatenation loses the caption's paragraph shape). Images go through Tesseract.js with a live progress callback in the UI, since OCR can take several seconds and a silent wait feels broken.

For "engagement improvements," I chose transparent, rule-based checks — hashtag count, emoji use, a question or call-to-action, opening-line length against feed-preview truncation, length against platform limits, average sentence length — over a black-box AI call. It's explainable, has zero latency/cost, and is easy to extend; swapping in an LLM prompt for richer suggestions is the natural next step.

Each file gets its own status (reading / OCR progress / ready / error) so failures are visible and specific, not a generic spinner. The interface borrows an editorial-markup metaphor — extracted text as a manuscript, suggestions as margin notes — to make the output legible at a glance.
