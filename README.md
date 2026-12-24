# mister-transmission-checkin

Backend for the **Mister Transmission** iPad customer check-in ("booking") app.
*(Renamed 2026-06-25 from `mister-transmission-backend`.)*

## What's in this repo
- **`server.js`** — Express 4 server. Serves `public/index.html` at `/` and handles
  `POST /checkin` → creates a customer + vehicle + repair order in **Shopmonkey**.
- **`public/index.html`** — copy of the intake form.
- **`shop-day.js`** — asks the ops dashboard's shop calendar whether the shop is closed today.
- **`voip/`** — VoIP.ms call-intelligence module (missed-call Slack alerts +
  CASL-guarded SMS text-back). Opt-in via `VOIP_ENABLED=1`; see `voip/README.md`.

## ⚠️ Live deployment note
As of 2026-06-25 the live Railway backend service is deploying the **`mister-transmission-form`**
repo (which was given a copy of this server) — **not** this repo. This repo holds the
canonical backend code.

To make this repo the live one again:
Railway → **mister transmission booking** project → **mister-transmission-backend** service →
**Settings → Source** → select **`mister-transmission-backend`** (old name; GitHub redirects it
here) → **Deploy**.

## Environment
- `SM_API_KEY` — Shopmonkey JWT bearer token (set on Railway, not in code).
- `CHECKIN_OFF` — shops whose form is switched off, e.g. `reddeer`. Clear it to switch back on.
- `SHOP_DAY_URL` (Red Deer) / `SHOP_DAY_URL_KELOWNA` — where to ask the ops dashboard whether the
  shop is open today. On a day it's closed there (a booked closure, a stat holiday) the form goes
  dark, like after hours; the staff PIN still reopens it. Not set, or no answer: the form ignores
  the calendar. See `shop-day.js`. (Set on Railway, not here: this repo is public.)

## Notes
- Express **4** only — Express 5 breaks wildcard routes.
- **Fleet** customers: do **not** send `firstName`/`lastName` to Shopmonkey — send
  `companyName` only.
