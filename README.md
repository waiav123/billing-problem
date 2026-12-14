# Billing Problem

Two language versions of one answer: what Apple's "billing problem with a previous purchase" message actually means.

- `/de/` — German: Abrechnungsproblem bei einem früheren Kauf
- `/pt-br/` — Brazilian Portuguese: problema na cobrança de compra anterior

## How the pages are built

Each page is a single static HTML file with inline CSS, a FAQPage JSON-LD block in its own language, canonical plus hreflang links to the other version, and a footer naming the source (Apple Support 118284, checked 2026-12-15).

The core claim on both pages: the message reports unpaid balance from an earlier order, not an expired card. While the balance is open, Apple's support page lists three blocked actions (new purchases, free app downloads, subscriptions), and a gift card balance can be redeemed to clear it. Changing the payment method alone does not settle anything.

## Files

- `index.html` — language chooser
- `de/index.html`, `pt-br/index.html` — the two articles
- `sitemap.xml` — three URLs with hreflang alternates
- `robots.txt`
