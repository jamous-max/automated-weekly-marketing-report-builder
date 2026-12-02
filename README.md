# Automated Weekly Marketing Report Builder (V3.1)

## Overview

A modular Python automation system that processes marketing CSV exports, detects ISO weeks automatically, aggregates weekly KPIs, performs structured week-over-week analysis, and generates:

- A formatted TXT executive report
- A structured PDF performance report
- A structured executive summary (rule-based in this public showcase)

Version 3.1 introduces a more structured reporting flow, clearer weekly performance labeling, risk-aware summaries, and stronger control over AI-generated output.

The full private implementation integrates AI with deterministic classification and risk-sensitive tone control.

**Note:** This public repository is a curated showcase version of the project. The public version runs locally with rule-based summaries. The private AI prompts, API integration and email automation implementation are not included. The bundled CSV contains fictional sample data.

---

## What This Project Does

- Loads marketing performance CSV from the `input/` folder
- Cleans and standardizes:
  - Column names
  - Numeric fields
  - Date columns
  - Missing values
- Detects ISO weeks automatically
- Processes each week independently
- Skips weeks already processed (via history tracking)
- Aggregates weekly KPI totals
- Calculates derived KPI:
  - CTR (Click-Through Rate)
- Performs week-over-week comparison
- Classifies each week into:
  - Baseline
  - Growth
  - Performance Drop
  - Efficiency Drop
  - Mixed Signal
  - Stable
- Assigns risk level:
  - High
  - Medium
  - Low
- Generates structured rule-based executive summaries
- Generates formatted TXT and PDF reports
- Maintains `history.csv` to prevent duplicate processing

---

## Weekly Report Includes

For each detected ISO week, the system generates:

- `summary_week_X.txt`
- `summary_week_X.pdf`

Each PDF report includes:

- Report title
- Week number
- Reporting period
- Executive overview (structured, rule-based)
- Week type classification
- Risk level tagging
- Aggregated KPI table:
  - Impressions
  - Clicks
  - CTR (%)
  - Conversions
  - Revenue

---

## Output Preview

The following screenshots demonstrate capabilities of the full private project. API endpoints, ZIP delivery and email automation are not included in this runnable public showcase.

### Automated Email Delivery

![Automated Email Delivery](docs/email_delivery.png)

### Generated Reports (ZIP Output)

![ZIP Reports Output](docs/zip_reports.png)

### FastAPI Endpoints

![FastAPI Endpoints](docs/fastapi_docs.png)

---

## AI Executive Summary (V3.1)

The executive summary layer is designed to produce short, structured, decision-friendly summaries based on weekly performance changes.

In this curated public version, the full prompt design and final AI summary logic are not included. The public implementation uses deterministic summaries and requires no OpenAI account or API key. The project structure still reflects how the summary layer fits into the reporting pipeline.

Architecture separation:

- Data Layer
- Comparison Layer
- Classification Layer
- AI Interpretation Layer

This separation helps keep the project modular, consistent, and easier to extend.

---

## Project Structure

```text
input/                      # Raw marketing CSV export
output/                     # Generated reports + history.csv

config.py                   # Paths and risk thresholds

src/
├── loader.py               # Reads CSV files
├── cleaner.py              # Cleans and standardizes data
├── aggregator.py           # Aggregates numeric totals + CTR
├── comparison.py           # Week-over-week comparison + classification
├── history_logger.py       # Tracks processed weeks
├── ai_payload.py           # Builds structured KPI payload
├── ai_summary.py           # Public-safe executive summary layer
├── summary_report.py       # Generates formatted TXT report
├── pdf_report.py           # Generates formatted PDF report

main.py                     # Runs full reporting pipeline
```

---
## How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Place CSV file inside

```
input/
```

### 3. Run

```bash
python main.py
```

Reports will be saved in:

```
output/
```

---

## Requirements

- Python 3.12 (recommended)
- pandas
- reportlab

---

## Future Improvements (Roadmap)

- Add CPA (Cost per Acquisition)
- Add ROAS calculation
- Add AOV tracking
- Add weighted risk scoring
- Add 4-week trend comparison
- Add token usage logging
- Add automation layer (n8n integration)
- Add dashboard interface
- Add error logging system

---

## Status

**Version 3.1 — Public portfolio showcase** of the structured AI-assisted reporting engine, with runnable rule-based summaries.

## Copyright and usage

Copyright (c) 2026 Ola Jamous (GitHub: @jamous-max). All rights reserved. See [LICENSE](LICENSE).

_Last updated: December 2026_
