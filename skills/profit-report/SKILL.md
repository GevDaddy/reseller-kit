---
name: profit-report
description: Build a reseller profit report from inventory.csv and expenses.csv for a week, month, quarter or year — revenue, profit, sell-through, best sources and categories, and slow inventory. Use when a reseller asks "how did I do this month", "what's my profit", "which thrift store is best", or wants a sales report.
---

# Profit report

## Steps

1. Load `inventory.csv` and `expenses.csv` (format: reseller-kit `docs/csv-format.md`). Ask for the period; default to last month.
2. **Compute with code, not in your head**, whenever you can run code. Show the numbers, not the formulas.

### Numbers to report

- Items sold, gross sales (sum of sold_price)
- Cost of goods sold (sum of cost for sold items)
- Fees + shipping on sales
- Item profit = gross − COGS − fees − shipping
- Other expenses (from expenses.csv in the period)
- **Net profit** = item profit − other expenses
- Average profit per sale, average days to sell (sold_date − acquired_date)
- Sell-through = items sold in period ÷ (items listed at start of period + items newly listed in period)
- Inventory on hand: count and total cost of unlisted + listed items

### Breakdowns

- Profit by **source** (which stores pay off)
- Profit by **category** and **platform**
- Top 5 sales by profit
- Slow movers: listed more than 60 days, with suggested actions (see pricing-helper)
- Unlisted backlog: items acquired more than 14 days ago still `unlisted`

3. End with three concrete suggestions for next month based on the data (e.g., "Goodwill Van Nuys averaged $18 profit per item vs $6 at the bins — shift sourcing time there").

If data is missing (blank costs, no sold dates), list which SKUs need fixing rather than guessing.
