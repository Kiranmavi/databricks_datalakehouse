# 🏏 Cricket Performance Analysis — Databricks Lakehouse Pipeline

![Power BI Dashboard](./dashboard-screenshot.png)

> End-to-end data engineering pipeline built on Databricks, processing 700+ cricket match records through a Bronze → Silver → Gold lakehouse architecture and surfacing insights via an interactive Power BI dashboard.

---

## 📌 Project Overview

This project demonstrates a production-grade data engineering pipeline applied to cricket performance data. Raw match records are ingested, validated, transformed and served to a Power BI reporting layer — following the same medallion architecture used in enterprise data platforms.

The dashboard surfaces insights across batting, bowling and match progression dimensions including runs, strike rates, economy rates, wickets and scoring patterns by over.

---

## 🏗️ Architecture

```
Raw CSV Data
     │
     ▼
┌─────────────┐
│   BRONZE    │  Raw ingestion — unvalidated, unprocessed
│   Layer     │  Databricks Delta Lake
└─────────────┘
     │
     ▼
┌─────────────┐
│   SILVER    │  PySpark transformations, joins, business logic
│   Layer     │  Null checks, type checks, range checks
│             │  Multi-stage data quality validation
└─────────────┘
     │
     ▼
┌─────────────┐
│    GOLD     │  Analytics-ready curated tables
│   Layer     │  Aggregated across 5+ performance dimensions
└─────────────┘
     │
     ▼
┌─────────────┐
│  Power BI   │  Serverless architecture deployment
│ Dashboard   │  12 DAX measures, 2-page interactive report
└─────────────┘
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Pipeline & compute | Databricks, Apache Spark |
| Transformations | PySpark, SQL |
| Storage | Delta Lake |
| Data quality | Multi-stage validation rules |
| Serving layer | Serverless architecture |
| Reporting | Power BI, DAX |
| Version control | Git / GitHub |

---

## 📊 Dashboard Features

The Power BI dashboard includes:

- **KPI cards** — Total Runs, Total Fours, Total Sixes, Wickets, Runs Per Over, Highest Strike Rate
- **Runs per over chart** — Match progression line chart across all overs
- **Batting table** — Player-level runs, strike rates and batting style breakdown
- **Bowling table** — Economy rate, maidens, overs, runs conceded and wickets per bowler
- **Fours & sixes by country** — Comparative pie charts (India vs Australia)
- **12 calculated DAX measures** powering all visuals

---

## 🔄 Pipeline Stages

### Bronze — Raw Ingestion
- Imported raw cricket match dataset into Databricks
- Stored as Delta tables without transformation
- Preserved raw source fidelity for reprocessing

### Silver — Transformation & Validation
- Applied PySpark transformations, joins and business logic
- Validation rules applied: null checks, type checks, range checks
- Structured data across 5+ performance dimensions
- Multi-stage data quality monitoring before promotion

### Gold — Curated Analytics Layer
- Aggregated, clean, analytics-ready tables
- Optimised for downstream Power BI consumption
- Deployed via serverless architecture

---

## 📁 Repository Structure

```
databricks_datalakehouse/
│
├── notebooks/
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_silver_transformation.ipynb
│   └── 03_gold_aggregation.ipynb
│
├── powerbi/
│   └── cricket_dashboard.pbix
│
├── data/
│   └── sample_cricket_data.csv
│
├── dashboard-screenshot.png
└── README.md
```

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/Kiranmavi/databricks_datalakehouse.git
```

2. Upload notebooks to your Databricks workspace

3. Attach to a cluster with the following:
   - Databricks Runtime 12.0+
   - Apache Spark 3.3+
   - Delta Lake enabled

4. Run notebooks in order:
   - `01_bronze_ingestion` → `02_silver_transformation` → `03_gold_aggregation`

5. Connect Power BI to the Gold layer tables via Databricks SQL endpoint

---

## 📈 Key Results

- Processed **700+ match records** through the full pipeline
- Applied **multi-stage data quality validation** before Gold promotion
- Built **12 DAX measures** powering the interactive dashboard
- Surfaced insights across **batting, bowling and match progression** dimensions
- Deployed curated data via **serverless architecture** to Power BI

---

## 👤 Author

**Kiran Balasubramanian**
- Portfolio: [kiran-balasubramanian.netlify.app](https://kiran-balasubramanian.netlify.app)
- LinkedIn: [linkedin.com/in/kiran-balasubramanian](https://www.linkedin.com/in/kiran-balasubramanian)
- GitHub: [github.com/Kiranmavi](https://github.com/Kiranmavi)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).