---
name: listing-writer
description: Write marketplace listings (title, description, item specifics, tags) for eBay, Poshmark, Mercari, Depop, Facebook Marketplace or Etsy from an inventory row or item photos. Use when a reseller asks to "write a listing", "list this", or "make descriptions for my unlisted items".
---

# Listing writer

Write a listing that is honest, searchable and fits the platform's limits.

## Inputs

An item row from `inventory.csv` (see reseller-kit `docs/csv-format.md`), photos, or a description from the seller. Ask which platform if it isn't clear.

## Platform rules

| Platform | Title limit | Style |
|---|---|---|
| eBay | 80 chars | Keyword-dense: Brand, item, model/style, size, color, material, era |
| Poshmark | 80 chars | Brand + item + size; friendly description |
| Mercari | 80 chars | Plain and clear |
| Depop | no title; description first line matters | Casual, trend words, 5 hashtags max |
| Facebook Marketplace | ~100 chars | Simple; include pickup area if the seller gives it |
| Etsy | 140 chars | Only vintage (20+ years old) or handmade items qualify |

## Description structure

1. One-line summary of what it is.
2. Key details: brand, size, measurements (ask for them for clothing: pit to pit, length, waist, inseam), material, color.
3. **Condition, stated honestly**, with every known flaw from `notes`. Never hide or soften flaws; returns and bad reviews cost more than a lower price.
4. Shipping/handling line if the seller has one.

## Never

- Claim authenticity of a luxury brand unless the seller confirms it was authenticated.
- Use brand names of things the item is not ("Nike style", "like Lululemon") — keyword spam can get listings removed.
- Invent measurements, materials or dates.

## Output

Give title, description, and item specifics / tags in copy-ready blocks. If writing for several unlisted items, do them one per section, then offer to update `status` to `listed` and set `platform` and `list_price` in `inventory.csv`.
