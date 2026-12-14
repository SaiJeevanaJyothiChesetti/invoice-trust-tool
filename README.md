# Invoice That Almost Got Paid: Jeevana Chesetti

## The problem, in my words
A clerk gets many invoices daily and has to pay them quickly. Sometimes a fake, duplicate, or tampered invoice comes - wrong vendor, wrong amount, or same invoice twice. If clerk pays it without checking, company loses money. My tool checks the invoice against PO details before payment and says SAFE TO PAY or DO NOT PAY.

## Questions I asked (and the answers), and questions I'd still ask
- Q: What should clerk enter? A: Expected vendor, expected amount, expected invoice number from PO.
- Q: What to check? A: Vendor match, Amount match, Invoice number match, COPY/DUPLICATE word.
- Q: Still to ask: Should tool connect to real accounting software? Should it store past invoices to catch duplicates automatically?

## Assumptions I made
- Clerk has PO details to compare with.
- Invoices are in English with clear Total and Invoice Number.
- One invoice is checked at a time.
- No server needed - checking happens in browser for privacy.

## What I built and how to run it
Built a single-page web tool `index.html` using HTML, CSS, JavaScript, PDF.js for PDF reading, and Tesseract.js for image OCR.
How to run:
1. Download this repo
2. Double-click `index.html`
3. Enter vendor, amount, invoice number, upload invoice PDF/Image
4. Click CHECK INVOICE
Live link: https://saijeevanajyothichesetti.github.io/invoice-trust-tool/

## How I checked it works
Test 1 - Correct invoice: Vendor ABC Suppliers, Amount 50000, INV-1023 -> SAFE TO PAY, Trust Score 100/100
Test 2 - Tampered amount: Same invoice but entered 60000 -> DO NOT PAY, Trust Score 70/100, Amount mismatch shown
Test 3 - Wrong vendor: Vendor mismatch flagged
Test 4 - Wrong invoice number: Invoice mismatch flagged
Test 5 - COPY word invoice: Warning shown
Full log in VERIFICATION_LOG.md

## How I used AI tools
Used Meta AI to help debug Streamlit setup, design the checker logic, and write the HTML version when Streamlit did not load on my laptop. All testing and final decisions were done by me.

## What I'd do next with more time
- Auto-save past invoices to catch duplicate invoice numbers automatically
- Bank details and GST number verification
- Export result as PDF report
- Multi-invoice bulk check

## Demo: <link to a 3-5 minute video>
[Paste your demo video link here]