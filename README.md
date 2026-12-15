# PaperTape — Browser-Local PDF, OCR, Image & Media Studio

<p align="center">
  <a href="https://papertape.org">
    <img src="https://papertape.org/og-card.png?v=6" alt="PaperTape — 100% Browser-Local File Studio (0 Bytes Uploaded)" width="100%" />
  </a>
</p>

**[PaperTape](https://papertape.org)** is a free suite of **149 100%-local browser tools** for PDF, OCR, image, and media workflows — built with WebAssembly, HTML5 Canvas, `pdf-lib`, `PDF.js`, and WebCodecs. Every file is processed strictly inside your browser tab — **0 bytes uploaded to any server**, `100/100/100/100` Mobile PageSpeed, no sign-up, and zero watermarks.

> **Verify live:** Open DevTools → **Network tab** on any tool (or visit [papertape.org/security](https://papertape.org/security)) to confirm zero file bytes leave your device.

---

## Wave 4 — New Local Studios

- **[Handwriting Notebook PDF Generator](https://papertape.org/tools/handwriting-notebook-pdf-generator)** — 8 natural handwriting fonts, ruled/Cornell/grid or custom paper photo, multiply-blend diagrams & multi-page PDF export
- **[Mermaid Diagram to 4x PNG, Vector SVG & PDF](https://papertape.org/tools/mermaid-diagram-to-png-svg-pdf)** — Flowcharts, Sequence, ER, State & Gantt diagrams exported at 4x Retina locally
- **[Quotation, Purchase Order (PO) & Delivery Challan PDF](https://papertape.org/tools/quotation-po-delivery-challan-pdf)** — 3-in-1 B2B billing studio with logo upload & multi-currency tax math
- **[EPUB to Print-Ready PDF Converter](https://papertape.org/tools/epub-to-pdf-converter)** — Pure-JS EPUB unpacker with chapter selection & A4/Letter/6x9 book layout
- **[LaTeX Equation to Vector SVG & 4x PNG](https://papertape.org/tools/latex-equation-to-svg-png)** — Self-contained vector SVG glyph paths & transparent 4x PNGs for slides and papers
- **[Color Palette & WCAG 2.1 / APCA Contrast Studio](https://papertape.org/tools/color-palette-wcag-contrast-studio)** — WCAG AA/AAA + APCA contrast with 1-click Auto-Fix, Tailwind 50–950 ramps & image palette extractor

---

## Most Popular Browser-Local Tools

### PDF Compression & Editing
- **[Compress PDF Under 500 KB](https://papertape.org/tools/compress-pdf-to-500kb)** — Deterministic binary-search compression for strict portal limits
- **[Compress PDF Under 1 MB](https://papertape.org/tools/compress-pdf-to-1mb)** — Exact target-size local PDF shrinking
- **[Make PDF Look Scanned](https://papertape.org/tools/make-pdf-look-scanned)** — Realistic micro-tilt, paper grain, and flatbed scanner contrast in 2 seconds
- **[PDF Editor](https://papertape.org/tools/pdf-editor)** — Edit, annotate, merge, split, flatten, and redact PDFs locally
- **[Sign PDF](https://papertape.org/tools/sign-pdf)** & **[Transparent Signature Maker](https://papertape.org/tools/transparent-signature-maker)**

### AI, Study & Multi-Language OCR
- **[AI Content Detector](https://papertape.org/tools/ai-content-detector)** — Unlimited words, zero sign-up, zero draft storage
- **[Plagiarism & Originality Checker](https://papertape.org/tools/plagiarism-checker)** — Local originality analysis with open-academic cross-checking
- **[Hindi OCR (Devanagari)](https://papertape.org/tools/hindi-pdf-ocr-to-text)** & **[Arabic OCR (RTL)](https://papertape.org/tools/arabic-pdf-ocr-to-text)**

### Developer, Privacy & Media Utilities
- **[HAR File Sanitizer & Secret Redactor](https://papertape.org/tools/har-file-sanitizer-redactor)** — Strip Bearer tokens, JWTs, and session cookies before sharing debug files
- **[.env & Server Log Secret Redactor](https://papertape.org/tools/env-log-secret-redactor)** — Scrub API keys and credentials locally
- **[Photo EXIF & GPS Metadata Scrubber](https://papertape.org/tools/photo-exif-gps-metadata-scrubber)** & **[C2PA Watermark Remover](https://papertape.org/tools/remove-ai-watermark-c2pa)**
- **[HEIC to JPG / PNG / PDF Converter](https://papertape.org/tools/heic-to-jpg-png-pdf-converter)** — Batch convert iPhone photos locally
- **[Video Compressor (Discord / WhatsApp)](https://papertape.org/tools/video-compressor-discord-whatsapp)** & **[Bank Statement PDF to Excel/CSV](https://papertape.org/tools/bank-statement-pdf-to-excel-csv)**

Explore the full catalog of **149 100%-local browser tools** at **[papertape.org/tools](https://papertape.org/tools)**.

---

## Architecture Highlights
- **Zero Backend Compute:** Static assets served via Cloudflare Pages (`$0/mo` server compute)
- **Strict Content-Security-Policy:** Outbound upload endpoints blocked at the browser layer
- **Performance:** `100/100/100/100` Google Mobile PageSpeed with lazy-loaded WASM/PDF engines (`CLS 0`)
- **AI & Search Discovery:** Open `robots.txt` + machine-readable [`llms.txt`](https://papertape.org/llms.txt)

## Links
- Website: https://papertape.org
- Engineering Blog: https://papertape.hashnode.dev
- Contact: `hello@papertape.org`
