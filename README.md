# durban-port-supply-chain-risk
End-to-end Python, MySQL, and Power BI pipeline analyzing Durban port congestion and supply chain risk.

# 🚢 Durban Port Supply Chain & Maritime Risk Monitor

An end-to-end **Data Engineering, NLP Sentiment Analysis, SQL Analytics, and Business Intelligence** pipeline that tracks and quantifies supply chain congestion risks at the Port of Durban—specifically analyzing the operational disruptions, vessel queues, and economic fallout surrounding the Navis N4 terminal operating system migration at the ICTSI-operated Durban Gateway Terminal (DGT).

---

## 📌 Project Overview

Port congestion at Durban—Sub-Saharan Africa’s largest container hub—creates immediate ripple effects across South African agricultural exports, automotive manufacturing, and regional trade corridors. Because early warning signs appear in unstructured news coverage long before official monthly port statistics are published, this project automates the extraction and quantification of live media reporting into a structured risk-monitoring cockpit.

### Key Capabilities
* **Automated Multi-Source Ingestion (Python):** Pulls live regional and global logistics news via the **GNews REST API** and **Google News South Africa RSS feeds**, handling rate limits and cross-source deduplication.
* **Unstructured-to-Structured NLP & Regex Extraction:** Scores article sentiment using **VADER Sentiment Analysis** (`-1.000` severe crisis to `+1.000` recovery), extracts quantitative delay durations (`days`) and vessel queue counts (`ships/vessels`) via regular expressions, and classifies articles across operational and economic risk themes.
* **Normalized Relational Database (MySQL):** Stores deduplicated records in a 3-table schema (`dim_sources`, `fact_news_articles`, `bridge_article_themes`) with analytical views powered by CTEs, `CASE WHEN` risk tiering, and window functions (`LAG()`, rolling averages).
* **Executive Risk Dashboard (Power BI):** Connects directly to production MySQL views with custom DAX measures to monitor crisis momentum, media outlet framing, and sector-level risk exposure.

---

## 🏗️ System Architecture

```text
┌─────────────────────────┐     ┌──────────────────────────────────┐
│  GNews API & Google     │     │  Python ETL & NLP Pipeline       │
│  News SA RSS Feeds      │────▶│  • Rate-limited API & XML fetch  │
└─────────────────────────┘     │  • VADER NLP sentiment scoring   │
                                │  • Regex delay/vessel extraction │
                                │  • Multi-tag theme classification│
                                └────────────────┬─────────────────┘
                                                 │ pymysql (INSERT IGNORE)
                                                 ▼
┌─────────────────────────┐     ┌──────────────────────────────────┐
│  Power BI Desktop       │     │  MySQL Database (durban_port_risk│
│  • KPI Risk Regime Cards│◀────│  • 3 Normalized Tables           │
│  • Crisis Momentum Chart│     │  • 3 Analytical Reporting Views  │
│  • Theme Exposure Bars  │     │  • Window Functions & CTEs       │
│  • Clickable News Feed  │     └──────────────────────────────────┘
└─────────────────────────┘
