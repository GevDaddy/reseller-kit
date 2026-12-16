---
name: inventory-intake
description: Log thrifted or sourced items into a reseller's inventory.csv from photos, a typed list, or a receipt. Use when a reseller says "log my haul", "add these to inventory", shares photos of items they bought to resell, or pastes a thrift store receipt.
---

# Inventory intake

Turn a haul (photos, a typed list, or a receipt) into clean rows in `inventory.csv`, using the format in `docs/csv-format.md` of the reseller-kit repo.

## Steps

1. **Find the file.** Ask where `inventory.csv` lives if you can't see it. If none exists, offer to create it with the header row:
   `sku,title,category,brand,size,condition,source,acquired_date,cost,list_price,status,platform,sold_date,sold_price,fees,shipping,notes`
2. **Collect the basics once for the whole haul:** where it was bought (`source`), the date (`acquired_date`, default today), and total paid if per-item costs are unknown.
3. **Identify each item.** From photos, read tags and labels for brand, size and material. Never guess a brand you can't see; leave it blank and note "brand unconfirmed".
4. **Split cost.** If only a total is known, split it evenly across items unless the seller gives per-item prices. Say that you split it.
5. **Assign SKUs** as `YYMMDD-NNN`, continuing the highest counter already used for that date.
6. **Draft a title** (max 80 characters): Brand + Item + Key detail + Size + Color/Era. No ALL CAPS, no "L@@K".
7. **Set status** to `unlisted`, leave list_price blank unless the seller gives one.
8. **Show the rows as a table** for the seller to check before writing them. Then append them to the file, never overwriting existing rows.

## Condition guide

- New with tags: original tags attached
- New: unworn/unused, no tags
- Like new: used once or twice, no flaws
- Good: normal wear, no major flaws
- Fair: visible flaws (note them in `notes`)
- For parts: not working or heavily damaged

## Tips to pass on

- Write the SKU on painter's tape on each item and the bin it goes in.
- Photograph flaws now while the item is in hand.
