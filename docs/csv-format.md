# Shared CSV format

Every skill and the tracker app read and write the same two files. Keep them in one folder (for example `my-shop/`).

## inventory.csv

| Column | Meaning | Example |
|---|---|---|
| sku | Your item ID. Format `YYMMDD-NNN` (date acquired + counter) | 261214-003 |
| title | Short listing title | Levi's 501 Jeans 32x30 Vintage USA |
| category | Clothing, Shoes, Home, Electronics, Toys, Books, Collectibles, Jewelry, Other | Clothing |
| brand | Brand or maker, blank if unknown | Levi's |
| size | Size or dimensions | 32x30 |
| condition | New with tags, New, Like new, Good, Fair, For parts | Good |
| source | Where you got it | Goodwill Van Nuys |
| acquired_date | YYYY-MM-DD | 2026-12-14 |
| cost | What you paid, in dollars | 6.99 |
| list_price | Current asking price | 45.00 |
| status | unlisted, listed, sold, donated, kept | listed |
| platform | Where it's listed or sold: eBay, Poshmark, Mercari, Depop, Facebook, Etsy, In store, Other | eBay |
| sold_date | YYYY-MM-DD, blank until sold | |
| sold_price | Sale price before fees | |
| fees | Platform and payment fees on the sale | |
| shipping | Shipping you paid on the sale | |
| notes | Anything else (flaws, location bin, etc.) | Bin A3; small stain left leg |

**Profit per item** = sold_price − cost − fees − shipping

## expenses.csv

| Column | Meaning | Example |
|---|---|---|
| date | YYYY-MM-DD | 2026-12-10 |
| category | Supplies, Shipping, Fees, Mileage, Rent, Software, Advertising, Equipment, Other | Supplies |
| amount | Dollars | 24.50 |
| vendor | Who you paid | Uline |
| notes | What it was for | Poly mailers 10x13, 100 pk |

Rules:
- Dates are always `YYYY-MM-DD`.
- Money is a plain number with no `$` or commas.
- First row is always the header row, exactly as written above.
