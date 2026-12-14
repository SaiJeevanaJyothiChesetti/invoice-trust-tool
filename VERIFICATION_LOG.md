# Verification Log
1. Clean PDF - All fields correct, Totals Match, Safe to Approve - PASS
2. Messy Scan Image - Vendor name low confidence, Clerk override used - PASS with human review
3. Duplicate Invoice - Same invoice uploaded twice, 2nd time flagged DUPLICATE RISK - PASS, main bug fixed
4. Wrong Total Invoice - Subtotal 1000 + Tax 100 = 1100 but Total 1200, flagged MISMATCH - PASS
5. Missing Vendor - Vendor Not Found, flagged Needs Review - PASS
6. Missing Invoice No - Invoice No Not Found, flagged Needs Review - PASS
How I checked: Created sample invoices in Word/PDF, uploaded one by one, checked UI warnings match expected result.