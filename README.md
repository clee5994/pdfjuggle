# PDFJuggle — **93 PDF tools. No uploads. No sign-up.**

> **93 PDF tools. No uploads. No sign-up.**
> Merge, compress, convert, edit, sign, OCR and translate PDFs right in your browser.

## ▶ Live demo — visit and use it free

**👉 Visit https://pdfjuggle.com and use all tools free — no sign-up needed.**

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=clee5994.pdfjuggle-demo)

Anyone can visit and use the live website. How many users can visit? **Unlimited visitors** — the site is open to everyone, worldwide, 24×7. Each visitor gets 20 free files per day. Click any demo below and you will be redirected to the live tool on pdfjuggle.com.

- **93 tools** — 82 free, 11 Premium
- **20 files per day free**, up to **1 GB** per file, 5 files at a time
- **20 languages** (English + 19)
- Files are processed in the browser wherever possible — no account needed to start

## What is this repository?

This is a **demo / sample repository**. It shows the product idea, UI patterns and
simplified example implementations so developers can see how PDFJuggle works and
try the live site.

It is **not** the production codebase. The full PDFJuggle source, admin panel,
payment integration and infrastructure configuration are private and are not
included here. The examples in `examples/` are small, original, standalone
demonstrations written for this repo — they are labelled DEMO and do not contain
production code.

## Features of the live product

| Category | Examples |
|---|---|
| Organise | Merge, Split, Rotate, Reorder, Extract pages |
| Optimise | Compress PDF (target-size options), Repair |
| Convert | PDF ↔ Word / Excel / PowerPoint / JPG, HTML to PDF |
| Edit | Edit text, Add text/images, Watermark, Page numbers, Redact |
| Sign & secure | Sign PDF, Protect, Unlock, Flatten |
| Intelligence | OCR (scanned → searchable), Translate keeping layout, Chat with PDF, AI Summarizer |
| Images | Compress, Resize, Convert, Background remover, Passport photo |

Premium (₹149/month or ₹99/month billed yearly) removes daily limits and ads.

## Screenshots

See the live site for current UI: https://pdfjuggle.com
Homepage, tool workspace and mobile layouts are shown there. (Screenshot files
can be added under `assets/` — placeholders only in this demo repo.)

## Tech stack (live product)

- **Backend:** PHP
- **Frontend:** HTML, CSS, vanilla JavaScript (client-side processing with
  PDF libraries in the browser)
- **Hosting / CDN:** shared hosting + Cloudflare
- **Payments:** Razorpay (Premium subscriptions)

## Examples in this repo

| Example | What it shows |
|---|---|
| `examples/merge-demo.html` | Drag-and-drop merge UI pattern (client-side stub) |
| `examples/split-demo.html` | Page-range split UI pattern (client-side stub) |
| `examples/compress-demo.html` | Target-size compress UI pattern (client-side stub) |

Open any example file in a browser. They demonstrate interface and flow only;
for real processing use https://pdfjuggle.com.

See `docs/ARCHITECTURE.md` for a high-level overview.

## Licence

Source-available demo licence — see `LICENSE`. In short: you may view, learn
from and run the demo examples for personal/educational use. Commercial reuse,
re-hosting as a competing service, and redistribution of the PDFJuggle brand
or product are **not** permitted.

## Contact

- Website: https://pdfjuggle.com
- Support: support@pdfjuggle.com
