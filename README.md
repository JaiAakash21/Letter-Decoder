# Letter Decoder — Build 2036 prototype


## Try Letter Decoder

- [Live prototype on Vercel](https://letterdecoder-goodfellas.vercel.app/)
- [Demo video (Google Drive folder)](https://drive.google.com/drive/folders/108ozCQhiZJGRpUlOq4R9C6r4UZ-Ha1lH)

## Deploy the public browser demo
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FJaiAakash21%2FLetter-Decoder)

The repository includes `vercel.json` and is ready for a static Vercel deployment. Select Other (no framework), leave the root directory at the repository root and deploy using the checked-in settings. **Hosted prototype:** [letterdecoder-goodfellas.vercel.app](https://letterdecoder-goodfellas.vercel.app/). The deployed browser demo supports fictional samples, pasted text, TXT uploads, multilingual curated explanations, checklist, reply drafts and calendar exports. Photo/PDF OCR and optional Ollama run only on the local Python server; no notice content is sent to the hosted server.

## Demo walkthrough
[Judging demo sequence](docs/demo-walkthrough.md) — approximately one minute. Watch the narrated walkthrough in the [Google Drive demo folder](https://drive.google.com/drive/folders/108ozCQhiZJGRpUlOq4R9C6r4UZ-Ha1lH).

## Fast demo (no setup)
Open `index.html` in a modern browser. Select PM-KISAN, switch to Tamil/Hindi, press Listen, complete checklist items, review the evidence and confirm the date, then export a calendar reminder. Five fictional notices are included. No internet or paid API needed for text demo; speech depends on installed browser/system voices. Portal links need internet.

## Live OCR on a laptop
1. Install Python 3.10+ and Tesseract OCR (Windows: install Tesseract and add its installation directory to PATH; Linux: `sudo apt install tesseract-ocr tesseract-ocr-tam tesseract-ocr-hin`). Install `eng`, `tam`, `hin` language packs. Check `tesseract --list-langs`.
2. In this folder run `python -m pip install -r requirements.txt`.
3. Run `python server.py` and open http://127.0.0.1:8000.
4. Upload JPG/PNG/WebP/PDF/TXT, choose the source language, press Read uploaded notice, review/edit OCR text, then Decode notice.

PDFs support up to five pages; images/files up to 8 MB. Keep the service local (not production hardened). No documents are persisted by the server. OCR may be inaccurate. Do not enter real sensitive data during the demo.

## Optional real local LLM
Install and run Ollama separately, download a multilingual model supported on your machine, then set `LETTER_DECODER_OLLAMA_MODEL` to its exact installed name before starting the server (PowerShell: `$env:LETTER_DECODER_OLLAMA_MODEL='your-model-name'`; Bash: `export LETTER_DECODER_OLLAMA_MODEL='your-model-name'`). The app calls the local Ollama service at 127.0.0.1:11434 for non-sample notices. The extra explanation is labelled unverified and cannot modify the extracted deadline or checklist. This path was not tested with a model. No LLM is required to run the demo.

## What actually works
- Responsive browser UI; live text/PDF/photo extraction using local Tesseract/PyMuPDF.
- Keyword classification; deterministic extraction of a single explicit English day-month-year deadline preceded by deadline wording. Ambiguous/relative/non-English date wording is intentionally flagged for review.
- Evidence excerpts, curated sample-specific Tamil/Hindi/English explanation, checklist, document suggestions, safe official starting links, editable reply and downloadable .ics reminder.
- For real arbitrary documents, generic localized guidance rather than pretending to have verified legal advice. No automatic filing or background reminders. Import the .ics file into a calendar and verify alerts.
- Optional local AI explanation. Full RAG, authoritative-source verification, production privacy/security, live BHASHINI, and broad multilingual semantic extraction are future work, not implemented here.

## 30-second judging demo
1. Click PM-KISAN sample, then Tamil.
2. Show the original evidence for the Aadhaar-bank mismatch and the extracted date.
3. Play the voice explanation (if Tamil voice installed).
4. Check action items and show the editable reply.
5. Confirm the fictional deadline and export the calendar reminder.

All sample documents are explicitly fictional; dates are illustrative. For a later demo, update dates in sample fixtures and the matching case text in the HTML. Never represent them as genuine notices or benchmark results.
