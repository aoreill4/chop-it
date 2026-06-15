# Chop It 🔪🧾

Split receipts, bills, and bar tabs with friends — and settle up in one tap.

## What it does

1. **Create a group** — add everyone who's splitting.
2. **Add a receipt** — snap a photo or enter it manually.
3. **Split it:**
   - **Chop it** — split the total evenly across the group.
   - **Itemized** — assign each line item to people, including items split multiple ways (e.g. shared fries).
4. **Reconcile** — Chop It checks that every line item, tax, and tip is accounted for before anyone pays.
5. **Settle up** — each person gets a pre-filled payment link (Venmo / others) to confirm and pay.

## Tech stack

- **Backend:** Python
- **Frontend:** TBD (mobile-first web)
- **Core engines:**
  - Receipt parsing (OCR + manual entry)
  - Split & reconciliation math
  - Payment links / payouts

## Status

🚧 Early development — setting up the foundation.

## A note on payments

Venmo does not offer a public peer-to-peer payments API, so Chop It does **not** silently move money. Instead it generates **pre-filled payment links** (recipient, exact amount, note) that each person taps once to confirm in their own payment app. This works for Venmo and can extend to Cash App, PayPal, and others.
