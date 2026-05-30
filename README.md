# NeuroCards — NFC Business Cards, Loyalty& Secure Badges

> Smart NFC cards that make connections effortless. Digital business cards, loyalty tags, and secure badges — tap to share links, profiles, and access.

## What it does

NeuroCards provides a complete NFC card product line:
- **Digital Business Cards** — tap an NFC-enabled phone to instantly share your contact info, LinkedIn, portfolio, or any URL
- **Loyalty Tags** — encode loyalty card data onto NFC tags for quick customer rewards programs
- **Secure Badges** — DESFire EV1/EV2 badges with encrypted access control for physical access systems
- **Bulk Encoding** — encode hundreds of cards with sequential or randomized UID mapping

## Live Product Pages

Each product has its own standalone HTML page:

| File | Purpose |
|------|---------|
| `neurocards_home.html` | Main landing page — product overview |
| `neurospark_client_form.html` | Client intake form — collect customer details for orders |
| `neurospark_order.html` | Order form — specify quantity, card type, encoding format |
| `neurospark_products.html` | Full product catalog with pricing tiers |
| `neurospark_client_intake_print.html` | Print-ready intake sheet for in-person orders |

## Usage

No server, no build step. Open any HTML file directly in a browser.

```bash
# Clone and open in browser
git clone https://github.com/mamuaminu/neurocards.git
cd neurocards
open neurocards_home.html
```

## Features

- **Tested on real devices** — iPhone (all models with NFC), Android (Samsung, Google Pixel, etc.)
- **DESFire support** — EV1 and EV2 cards with AES-128/256 encryption
- **UID mapping** — every order includes a UID map spreadsheet
- **Bulk encoding** — one-off and high-volume encoding tools included
- **Print-ready forms** — client intake and order forms designed for printing

## Product Tiers

| Product | Use Case | Encoding |
|---------|----------|----------|
| **Basic NFC** | Business cards, loyalty | NDEF URL/text |
| **DESFire EV1** | Secure access badges | AES-128, multiple app IDs |
| **DESFire EV2** | Enterprise access control | AES-256, with additional features |
| **Custom** | Branded cards with logo | All formats |

## Deploy

Static HTML — deploy to any hosting:

```bash
# Netlify Drop — drag-and-drop the folder
# GitHub Pages — push to a repo, enable Pages
# Vercel — vercel --prod
# Any web server — upload the folder
```

## Files

```
neurocards/
├── index.html                           # Landing page
├── neurocards_home.html                 # Home page
├── neurospark_client_form.html          # Client intake form
├── neurospark_order.html                # Order form
├── neurospark_products.html             # Product catalog
├── neurospark_client_intake_print.html  # Print-ready intake sheet
└── README.md                            # This file
```

---

By Muhammad Aminu Musa
