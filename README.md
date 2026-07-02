# Broker Recruiting Scorecard — CoStar Sale & Lease Comps

Internal tool for Foremost Commercial Real Estate. Turns weekly CoStar sale-comps exports into a
recruiting scorecard: an auto-scored, auto-organized Excel workbook the sales director uses to track
broker outreach, deal activity, and competitive positioning by market.

**Author / Maintainer:** BG ([e.eufracio@foremost-cre.com](mailto:e.eufracio@foremost-cre.com))
**Primary user:** Ryan, Sales Director

## What it does

- Ingests one or more CoStar sale-comps exports (`.xlsx`) and combines them into a single dataset.
- Optionally ingests CoStar lease-comp PDF report(s) too — parsed automatically (address, building,
  lease economics, tenant, and broker contacts) and merged into the same asset classes as sale deals,
  tagged with a **Deal Type** column. Leasing Company → Listing credit, Tenant Representative → Buyer
  credit; Landlord is captured but never credited (property owner, not a broker). Lease $ volume =
  Annual Rent × Term; when Term isn't disclosed (common in real CoStar exports), a median Term for
  that asset class is estimated so a $ figure is still computable, flagged the same way imputed sale
  prices are (**Price Basis: Estimated/Disclosed**).
- Auto-classifies every deal into a property-type **asset class**: Industrial, Multifamily, Retail, and
  Office each keyword-group (any CoStar subtype or parenthetical — e.g. `Retail (Strip Center)`,
  `Office (CBD)` — collapses into the base type). Every other type (Flex, Land, Hospitality, ...)
  gets its own asset class, also collapsing subsection parentheticals to one asset class per base type.
- Scores every broker per asset class and overall, using a configurable weighted formula (deal count,
  volume, average deal size).
- Builds a **Competitive Landscape** tab ranking brokerage *offices* (Firm × City) by production, so
  multi-office firms (e.g. CBRE, JLL) are compared office-to-office rather than blended into one row.
- Carries the director's touchpoint notes, broker emails, and phone numbers forward automatically
  week to week via a master ledger (`broker_recruiting_ledger.csv`) and the prior week's marked-up
  scorecard.
- Outputs a styled, protected Excel workbook: Dashboard, This Week & Month-to-Date, Top 100 Brokers,
  Competitive Landscape, one tab per asset class, Review Queue, Broker Merges, and a READ ME tab.

## Requirements

- Runs in **Google Colab** (uses `google.colab.files` for the upload picker).
- To run outside Colab: install the packages in `requirements.txt` and replace the upload cell with
  local file paths — see the note at the top of `requirements.txt`.

```bash
pip install -r requirements.txt
```

## Weekly usage

1. Open the notebook in Colab and run **Runtime → Run all**.
2. When prompted, upload (you can select several files at once):
   - **CoStar sale-comps export(s)** (`.xlsx`) — required, one or more (e.g. per city/region).
   - **CoStar lease-comp report(s)** (`.pdf`) — optional, one or more.
   - **Last week's `broker_recruiting_ledger.csv`** — carries deal history forward (skip on first run).
   - **Last week's marked-up scorecard** (`Broker_Recruiting_Scorecard.xlsx`) — carries the director's
     Status/Contacted/Notes forward (skip on first run).
3. Download the two output files when the run finishes:
   - `Broker_Recruiting_Scorecard.xlsx` — the scorecard for the director to review and mark up.
   - `broker_recruiting_ledger.csv` — the updated master ledger. **Save this** and upload it next run.

If a download doesn't start automatically, use the Colab **Files panel** (left sidebar) → `/content/`
→ right-click the file → Download.

## Repository structure

```
.
├── Broker_Recruiting_Scorecardv01.ipynb   # the notebook — config, engine, and run cells
├── requirements.txt                       # Pyt