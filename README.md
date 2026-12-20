# Hua Yang · Quotation Calculator

A one-page quotation tool for Hua Yang used-car sales: all-in price, trade-in, fees, MAS loan limits, instalment, EIR, and a branded PDF / WhatsApp quote.

Plain HTML + JavaScript. No build step, no server, no install.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole calculator (layout, styles, logic) |
| `logo.png` | Hua Yang logo, used on the page and the PDF |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it online with GitHub Pages

1. On github.com, click **New repository**. Name it e.g. `quotation-calculator`. Choose **Public** (free GitHub Pages needs a public repo on a free account) and click **Create repository**.
2. On the new repo page, click **uploading an existing file**. Drag in `index.html`, `logo.png`, `README.md` and `.nojekyll` (on a Mac, press `Cmd+Shift+.` in Finder to see `.nojekyll`). Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**. Click **Save**.
4. Wait about a minute. Your link appears at the top of the Pages screen:
   `https://<your-username>.github.io/quotation-calculator/`

To update later: open `index.html` in the repo, click the pencil (edit) icon or upload the new file over it, and commit. The site refreshes within a minute or two.

## Rules built in (check these when rules change)

- **Loan limit (MAS):** 70% of price if loan OMV ≤ $20,000, else 60%. Max 7 years and not past COE expiry.
- **Loan OMV for used cars (MAS):** OMV − (age in full months ÷ 120 × OMV). For cars imported used: OMV − (A1 − A2) × OMV ÷ (120 − A2). Never below $0.
- **Tenure default:** COE left minus 1 month (house rule), max 84 months.
- **PARF (LTA):** before Budget 2026, 75% → 50% of ARF by age, cap $60,000 (registered from Feb 2023). Budget 2026 schedule (COE from the 2nd February 2026 bidding onwards): 30% → 5%, cap $30,000. "Auto" picks by registration date; override with the PARF rules dropdown.
- **Interest:** flat rate. EIR is an estimate unless the bank's EIR is entered.

Rules are in `index.html` inside `parfPct`, `parfVal`, `loanOmv` and `calc` — search for those names.

## Notes

- **sgcarmart fill:** open a listing, select all, copy, and paste the page text. The page reads Price, Reg Date, OMV, ARF, Road Tax and COE left on the device. Pasting a link only works inside Claude.
- **PDF:** needs an internet connection the first time (loads html2canvas and jsPDF from cdnjs). **Print** works offline; choose "Save as PDF" in the print dialog for a PDF too.
- "Prepared by" and the last interest rate are remembered in this browser only.
- Quotes are indicative. Loan approval and rates are always subject to the bank.
