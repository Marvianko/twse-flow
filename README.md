# TWSE FLOW

Live dashboard of institutional capital flows on the Taiwan Stock Exchange, with a TWSE Volatility Index (Cboe VIX method on TAIEX options).

**Author:** 郭恆榮 · Master's Program, Department of Finance, National Kaohsiung University of Science and Technology (NKUST)
**Live page:** `https://<your-github-account>.github.io/twse-flow/`

## What it shows

| Section | Content | Source |
|---|---|---|
| Spot capital flow | Net money of foreign investors, investment trusts and dealers per stock and per sector | TWSE T86, BFI82U, MI_INDEX |
| Sector A → B | Estimated rotation between sectors within each investor type (allocation estimate, not an observed transfer) | derived from T86 |
| Live session | Estimated flow during trading (Chaikin close-location value), order-book imbalance, 15-minute signals | TWSE MIS |
| TWSE Volatility Index | 30-day implied volatility from TXO quotes, at the close and every minute during the session | TAIFEX OpenAPI, TAIFEX MIS |
| Fear & Greed, valuation, news | Percentile index of six market inputs; P/E, P/B, DCF, EV/EBIT; material information | TWSE OpenAPI, MOPS |

Every formula is shown on the page (Method buttons). All data are official, free and public.

## How it works

```
TWSE / TAIFEX APIs  ──►  Google Apps Script "Sync" (timers, cache, history)  ──►  this page (GitHub Pages)
                                         └──►  three e-mail reports a day (Word + Excel in Google Drive)
```

The page is a single static HTML file. It reads live data from the Sync, whose public address is built into `index.html` (`DEFAULT_SYNC`). Another Sync can be used with `?sync=<web app URL>`.

## Publish (one time)

1. Create a public repository named `twse-flow` and upload `index.html` and this `README.md`.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.**
3. After about a minute the site is live at `https://<your-github-account>.github.io/twse-flow/`.

## Before sharing the link

- In Apps Script: **Project Settings → Script properties** → add `ADMIN_KEY` = a secret word. Visitors can read everything; only requests with the key can start report e-mails or rebuild the backtest export.
- Open the page once on your own computer as `…/twse-flow/?key=<secret word>`; the browser remembers it. Never put the key in this repository.
- Optional: Script property `PAGE_URL` = the GitHub link, so every report e-mail links to the live page.

## Update

Upload a new `index.html` (Add file → Upload files → Commit). Code changes to the Sync are made in Apps Script and published with **Deploy → Manage deployments → New version** (the address stays the same).

## Notes

- Data are for research and teaching, not investment advice. Live figures before 15:00 are estimates and are replaced by the official T86 data after the close.
- The flow "from sector A to sector B" is an allocation estimate: the exchange does not publish who traded with whom.
- A free Google account allows about 20,000 external requests and 90 minutes of timer run time per day; the Sync caches answers so many visitors do not add load.
