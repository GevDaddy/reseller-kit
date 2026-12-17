# 🧾 Reseller Kit

**Free, open-source tools for thrift flippers and resale sellers:** Claude skills that log your hauls, write listings, price items and report your real profit, plus a free inventory & profit tracker that runs in your browser.

No subscription. No account. Your data stays yours.

**▶ [Try the tracker live](https://gevdaddy.github.io/reseller-kit/tracker/)** (click *Import / Export → Load sample data*)

![Reseller Kit tracker dashboard](docs/tracker-preview.svg)

---

## What's inside

### 🤖 Claude skills (`/skills`)

| Skill | What it does | Say something like |
|---|---|---|
| **inventory-intake** | Turns haul photos, receipts or a typed list into inventory rows with SKUs, titles and costs | "Log my Goodwill haul" + photos |
| **listing-writer** | Writes eBay, Poshmark, Mercari, Depop, Facebook or Etsy listings that fit each platform | "Write eBay listings for my unlisted items" |
| **pricing-helper** | Prices from *sold* comps and shows your profit after fees and shipping | "What should I price this Pyrex bowl at?" |
| **expense-tracker** | Logs supplies, mileage and fees from receipts | "Log these 3 receipts" |
| **profit-report** | Monthly profit, best sources, best categories, slow movers | "How did I do last month?" |

### 📊 Tracker app (`/tracker`)

A single-page app: inventory, sales, expenses and a profit dashboard (profit by store, category and platform, slow movers, days to sell). Works offline, saves in your browser, imports and exports CSV.

**Try it:** use the live version at https://gevdaddy.github.io/reseller-kit/tracker/, or open `tracker/index.html` in any browser. Click **Import / Export → Load sample data** to look around.

### 🔗 They work together

The skills and the tracker share one simple CSV format ([docs/csv-format.md](docs/csv-format.md)). Let Claude log your haul into `inventory.csv`, import it into the tracker, mark items sold as they go, then export and ask Claude for your monthly report. It also opens in Excel or Google Sheets.

---

## Install the skills

**Claude app (claude.ai / desktop):**
1. Download this repo (green **Code** button → **Download ZIP**).
2. Zip each folder inside `skills/` on its own (for example `inventory-intake.zip` containing `inventory-intake/SKILL.md`).
3. In Claude, go to **Settings → Capabilities → Skills** and upload each zip. (Menu names can change; look for "Skills".)

**Claude Code:**
```bash
git clone https://github.com/GevDaddy/reseller-kit.git
cp -r reseller-kit/skills/* ~/.claude/skills/
```

Then just talk to Claude normally: "log my haul", "price this", "how did I do this month".

---

## Host the tracker free (GitHub Pages)

Want your own copy? Fork this repo → **Settings → Pages** → Source: `main` branch, `/ (root)` → Save. Your tracker will be at `https://<your-username>.github.io/reseller-kit/tracker/`.

---

## Contributing

New here? Great. Pick one of the [good first issues](https://github.com/GevDaddy/reseller-kit/labels/good%20first%20issue) (most need no coding) and read [CONTRIBUTING.md](CONTRIBUTING.md). Ideas especially welcome from people who actually flip: new platforms, new skills (bundling, cross-listing, sourcing trips), and tracker features.

⭐ **If this saves you time, star the repo.** It helps other resellers find it.

## License

MIT. Free to use, change and share, including commercially. See [LICENSE](LICENSE).

*Not tax or legal advice. Fee rates and tax rules change; check current numbers with your platform and a tax professional.*
