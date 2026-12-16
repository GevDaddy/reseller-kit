---
name: expense-tracker
description: Log business expenses for a reseller or small shop into expenses.csv from receipts, photos, bank statement lines or a typed list, and categorize them. Use when a reseller says "log this receipt", "add my expenses", "track my mileage", or shares receipts.
---

# Expense tracker

Keep `expenses.csv` (see reseller-kit `docs/csv-format.md`) complete so the seller knows their real profit and has records at tax time.

## Steps

1. Find or create `expenses.csv` with the header `date,category,amount,vendor,notes`.
2. Read each receipt or line. Pull date, vendor, total and what it was for.
3. **Categorize** into: Supplies, Shipping, Fees, Mileage, Rent, Software, Advertising, Equipment, Other.
4. **Inventory purchases are not expenses here.** Thrifted items go into `inventory.csv` as item cost (use the inventory-intake skill). Ask if a receipt mixes the two.
5. **Mileage:** log the miles and purpose in notes. Ask the seller for the rate they use; the IRS standard rate changes yearly, so don't state one from memory.
6. Flag duplicates (same date, vendor and amount as an existing row) before adding.
7. Show rows as a table, confirm, then append.

## Remind the seller

- Keep the original receipts or photos; the CSV is a log, not proof.
- This is record-keeping help, not tax advice. For deductions, check with a tax professional.
