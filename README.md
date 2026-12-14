# The Invoice That Almost Got Paid: Sai
## The problem, in my words
Council staff manually retype hundreds of invoices. One was paid twice. Clerk needs a tool that extracts fields, but more importantly tells what is safe and what needs human check. Trust is the main feature, not just extraction.

## Questions I asked (and the answers), and questions I'd still ask
Questions I would ask Council:
1. What is payment system? SAP / Tally / Custom?
2. Duplicate definition? Same Vendor + Invoice No + Amount?
3. PDF only or scanned images also?
4. Who can approve? What is approval limit?
5. Tax rules - GST/VAT?

Answers: No answers received before deadline, so I assumed below.

## Assumptions I made
1. Invoice is in English
2. Currency is INR / £ / $ - symbol is kept as-is
3. Duplicate = Same Vendor + Same Invoice No + Same Total
4. No real AI API key, so used PDF text + OCR + Regex + Rules. This is transparent and auditable.
5. Clerk will always do final approval, tool only recommends.

## What I built and how to run it
Built with Python + Streamlit.
`pip install -r requirements.txt`
`streamlit run app.py`
Features: Upload PDF/Image, Extract Vendor/Invoice No/Dates/Line Items/Totals, Confidence badges, Totals validation, Duplicate detection, Clerk Approve/Review decision, Audit trail in session.

## How I checked it works
See VERIFICATION_LOG.md - Tested 6 invoices: Clean, Messy Scan, Duplicate, Wrong Total, Missing Vendor, Missing Invoice No.

## How I used AI tools
Used Meta AI / ChatGPT for planning, code structure, regex help, README drafting. I reviewed every line, tested manually, and fixed duplicate logic myself. Transcript attached as ai-transcript.txt / share link.

## What I'd do next with more time
1. Connect real LLM with structured JSON output for messy scans
2. Save to SQLite/Postgres instead of session memory for permanent duplicate check
3. Role-based login for clerks, full audit log with timestamp
4. Export to CSV for payment system

## Demo: <paste your Streamlit Cloud link / YouTube link>