# Koverge

**[Live demo](https://claude.ai/artifact/XvCgr6kpocSgHNXygZkUYY)** | Concept prototype

> Koverge is a design concept, not a real company or financial product. All stats, testimonials, license details and pricing are sample data.

Car repair coverage and financing for every driver. This repo holds the Koverge website prototype.

## What it does
- **Koverge Finance**: pay a repair shop now, repay in 3, 6 or 12 months at a flat 18.5% APR, no credit check.
- **Koverge Coverage**: monthly plans (Basic $19, Standard $29, Complete $49) that cover up to 80% of mechanical and electrical repairs. Engine coverage is on the Complete plan only, capped at $1,200 per claim.
- Interactive car diagram showing what is covered and typical repair costs.
- Financing calculator and multi-step intake form.
- AI quote assistant chatbot (client-side, no backend) for coverage questions, cost estimates and payment calculations.

## Run it
It is a single static page. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Stack
Vanilla HTML, CSS and JavaScript. Fonts: DM Sans and Fraunces (Google Fonts).

## Status
Prototype. Forms and the chatbot are simulated; nothing is sent to a server.
