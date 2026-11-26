# Invoice Settlement Tracker (unofficial concept for Drip Capital)

I was reading how Drip's export finance works: 80% advance, the buyer pays Drip, and the exporter gets the rest minus charges. The last step is the hardest to follow, so I tried a tracker that matches buyer remittances to invoices and explains every balance line by line. Sample data only.

**Live:** https://khushboo-malik.github.io/drip-settlement-tracker/

- Matching: invoice no. in bank reference, then near-amount for the same buyer (bank-charge tolerance), then a combination of open invoices (one payment covering two invoices).
- Each remittance is applied once (keyed on bank ref + amount + date), so a re-sent bank file never double-counts.
- Fee accrues per day from advance date to collection date; balance = collected − advance − fee.

Plain HTML/JS, no backend. Built by Khushboo Malik.
