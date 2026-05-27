# AI Companies Valuation Dashboard

Interactive Tableau dashboard analyzing valuation, growth, and profitability metrics across 15 public companies in the artificial intelligence sector.

## Live Dashboard

**[View interactive dashboard on Tableau Public →](https://public.tableau.com/app/profile/matias.juarez6493/viz/AICompaniesValuationMay2026/Dashboard1)**

![Dashboard Preview](dashboard_preview.png)

## Business Question

Which AI-exposed public companies offer the best combination of growth and valuation? Where is the market pricing premium expectations vs. delivering reasonable risk-reward?

## Methodology

I analyzed 15 publicly traded companies grouped into 4 AI exposure categories:

- **AI Infrastructure** — NVDA, AMD, ALAB, ARM (chips and hardware)
- **AI Cloud** — MSFT, GOOGL, AMZN, NBIS, IREN (compute infrastructure)
- **AI Software** — META, PLTR, CRM, ORCL (platforms and applications)
- **AI-Enabled** — LMND, IBM (legacy businesses leveraging AI)

Data was sourced from Yahoo Finance via the `yfinance` Python library, including market capitalization, P/E ratios, revenue growth, profit margins, and ROE.

## Key Findings

The market cap distribution is extremely concentrated — NVDA, GOOGL, MSFT and AMZN account for the majority of total AI-exposed market value.

NVDA is in a unique position: it combines high revenue growth (85%) with a reasonable forward P/E, justifying its leadership in the sector.

ALAB and PLTR show high growth but at premium valuations, indicating the market is pricing future expectations aggressively.

Mature large caps (MSFT, GOOGL, AMZN, META) cluster in the moderate P/E range (15-25) with modest growth (15-30%), representing conservative AI exposure.

## Tech Stack

- **Python** — pandas, numpy for data manipulation
- **yfinance** — Financial data acquisition
- **Tableau Public** — Interactive dashboard
- **Google Colab** — Analysis environment

## Files

- `AI_Valuation.ipynb` — Full analysis notebook
- `ai_companies_dashboard.csv` — Cleaned dataset used in Tableau
- `dashboard_preview.png` — Static preview of the dashboard

## About

Built as part of my portfolio for Business Analyst roles. Combines my finance background (derivatives trading, quantitative finance) with data visualization to deliver investment-ready insights on the AI sector.
