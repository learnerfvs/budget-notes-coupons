# BudgetNotes coupon catalogue

`coupons.json` in this folder is the source file for the hosted coupon catalogue:

- Live URL: `https://learnerfvs.github.io/budget-notes-coupons/coupons.json`
- Hosted repo: `learnerfvs/budget-notes-coupons` (public GitHub Pages, branch `main`, root)

The app ships the same file bundled as an offline fallback and refreshes from the live URL at most once every 24 hours.

## How it works

- A coupon code is only an alias for a Play one-time product, never a secret.
- `validFrom` is inclusive and `validUntil` is exclusive, both in UTC.
- The app never uses prices or `percentOff` from this file for display. The discount % and savings are always derived from the real Google Play prices of the base product and the discount product. `percentOff` is only a sanity gate (must be greater than 0); the discount product must also be genuinely cheaper in the store.
- No user identifiers are sent when fetching this file.

## Current coupon

| Code | Product ID | Offer window (UTC) |
|---|---|---|
| `CHRISTMAS` | `budgetnotes_pro__50` | 2026-12-01 00:00:00 through 2027-01-06 23:59:59 (`validUntil` = `2027-01-07T00:00:00Z`) |

Base product: `budgetnotes_pro_lifetime`.

## Updating

1. Edit `coupons.json` here.
2. Copy it to the root of the `learnerfvs/budget-notes-coupons` repo and push to `main`.
3. Confirm `https://learnerfvs.github.io/budget-notes-coupons/coupons.json` returns the new JSON (HTTP 200, `Content-Type: application/json`).
4. Publish a new app version only if the bundled fallback also needs to change.
