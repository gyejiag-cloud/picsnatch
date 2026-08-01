# picsnatch.com

Marketing site for **PicSnatch**. Single self-contained `index.html` — no build step,
no dependencies, no external network requests.

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Before going live

| Placeholder | What to do |
| --- | --- |
| `YOUR_FORM_ID` | Create a form at [formspree.io](https://formspree.io) and paste the endpoint into `index.html` — **two places**, the hero form and the CTA form. Until then the form tells visitors to email instead of faking success. |
| `hello@picsnatch.com` | Point it at a mailbox that exists. |

## Content status

⚠️ **All product copy is an unapproved draft.**

### What research actually turned up

Almost nothing. Specifically:

- The LinkedIn profile is **not in Apollo's database** (0 results on an exact
  profile-URL lookup).
- Web search finds the profile itself but no other trace of him — no company, no
  press, no product.
- The profile appears to be close to empty: listed at **"StealthMode"**, education
  **Delhi University**, location **New Delhi (110001)**, and **3 connections**.
- **"PicSnatch" has no web presence at all** — no company, app or product by that
  name.

So the only accurate things on this page are **his name, his location, and his
LinkedIn URL**.

### What was invented

Everything else: the positioning (per-person photo delivery for events using face
matching), every feature, principle, problem and how-it-works claim, the "Founder"
title, and the sample event panel in the hero (`Aarav & Meera`, the 4,182 photos,
the 61 matches, the 3m 12s).

The positioning was inferred from the domain name reading as *pics* + *snatch* —
pulling your own photos out of a pile that is too big to search.

The founder bio is deliberately a single claim-free line ("Building PicSnatch.
Currently in stealth") so that **nothing about his background is fabricated**.
Replace it with real detail when you have it.

No funding, investors, customers, logos, testimonials or metrics are claimed
anywhere on the page. Keep it that way unless the claims are true.

### One thing worth flagging to the client

The invented product does **face recognition on guests at events**. That is a
genuinely regulated area — India's DPDP Act treats this kind of processing
seriously, and the EU AI Act and GDPR are stricter still. The site's privacy
section makes four hard commitments (no stored faceprints, no cross-event
matching, no training or resale, unilateral guest opt-out).

Those commitments are currently **marketing copy for a product that does not
exist**. If he builds something different, this section becomes a liability rather
than an asset. It should be confirmed or rewritten before launch, not after.

No real photographs of any person appear on this page. The hero mosaic is built
from CSS gradient tiles, not images.

## Deploy

⚠️ **This domain is not on Cloudflare** — same situation as `shopnobi.com`.

`picsnatch.com` uses **Namecheap nameservers** (`dns1/dns2.registrar-servers.com`).
The apex has no A record and does not respond; `www` is a **Namecheap parking page**
(`parkingpage.namecheap.com` → `parking.d.parity.domains`).

Two options:

1. **Move the zone to Cloudflare**, then deploy via Cloudflare Pages as with the
   other sites (preset None, empty build command, output `/`).
2. **Keep Namecheap DNS** and point records at whichever static host you choose —
   Cloudflare Pages, Netlify and Vercel all work with external DNS via CNAME.

Either way the parking page needs to be removed first.
