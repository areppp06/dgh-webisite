# Digital Havooc — Landing Page

Marketing landing page for **Digital Havooc**, an AI-assisted camera billing product for F&B
outlets. A cashier photographs a customer's plate and the system detects each dish, prices it
from the outlet's menu, and generates the bill automatically.

**Company:** DAIMOMT ARMADA HOLDING SDN BHD
**Registration No.:** 17267829 (Malaysia)

## What this is

A single self-contained static landing page (`index.html`) — no build step, no dependencies
except Google Fonts. It covers the hero, how-it-works, features, value proposition, pricing,
a call-to-action band, a demo request form and the company footer.

## Run locally

```bash
# any static server works
python3 -m http.server 1212
```

## Deployment

Served by nginx on port **1212** from `/var/www/digitalhavooc`.

- Public hostname: `digitalhavooc.arepp.cloud`
- DNS: CNAME `digitalhavooc.arepp.cloud` → `ddns.arepp.cloud` (DNS-only)
- Reverse proxy: Nginx Proxy Manager (`10.0.0.105:81`) → `10.0.0.25:1212`, Let's Encrypt SSL enforced

## Customising

- All copy, pricing and contact details are inline in `index.html`.
- Update the WhatsApp number (`https://wa.me/...`), email and phone in the hero CTA, contact
  section and footer before going live.
- Colours are driven by CSS variables in `:root`.

## Notes

The demo request form is client-side only (shows a confirmation). Connect it to a backend or a
form service to actually capture leads.
