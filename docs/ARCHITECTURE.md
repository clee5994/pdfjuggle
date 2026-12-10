# PDFJuggle — Architecture Overview (Demo)

High-level overview of how the live product at https://pdfjuggle.com works.
This document describes concepts only; production code is private.

## Principles

1. **Browser-first processing** — wherever technically possible, files are
   processed on the user's device so documents do not need to be uploaded.
2. **Preserve format and layout** — converters and translation aim to keep the
   original design, ordering and content; limitations are disclosed.
3. **Free without sign-up** — 20 files/day, up to 1 GB, no account required.
4. **Localised** — 20 languages with per-language tool pages.

## Request flow (conceptual)

```
Browser ──► Tool page (PHP-rendered shell, localised)
   │
   ├─► Client-side engine (JavaScript PDF libraries) for most tools
   │
   └─► Server-side helpers only where the browser cannot do the job
        (e.g. heavy conversion / OCR), with short-lived temporary files
```

## Layers

| Layer | Role |
|---|---|
| Presentation | PHP templates, shared layout, themes (Maximalist / Dark Mode), 1200px container |
| Tool registry | Data-driven catalogue: slug, category, free/premium, translations |
| Processing | Client-side JS engines; server helpers for heavy jobs |
| Accounts & Premium | Optional accounts; Premium removes limits/ads; expiry-aware subscriptions |
| Content | Blog (228+ posts × 20 languages), keyword landing pages embedding real tools |
| SEO | Canonicals, hreflang, sitemap, unique per-tool content |

## What is NOT in this demo repo

- Production source code and admin panel
- Payment, advertising and analytics configuration or keys
- Database schema, credentials, user data
- Deployment / hosting configuration

For the real product, visit https://pdfjuggle.com.
