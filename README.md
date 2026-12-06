# Mobility Data Platform

A hands-on Data Engineering project focused on urban mobility analytics, data ingestion, data quality, and analytical engineering.

The objective is to build a reproducible data platform from raw mobility records to structured, analytics-ready datasets, progressively applying modern Data Engineering practices.

## Project Overview

Urban mobility generates large volumes of operational data. Turning these records into reliable business intelligence requires more than dashboards: it requires robust ingestion, data validation, transformation, storage, and documentation.

This project explores that engineering lifecycle using NYC Yellow Taxi trip data.

* **Current development environment:** Android phone, Google Colab, Hugging Face, and GitHub.

## Objectives

* Explore and understand real-world mobility datasets.
* Build Python-based data ingestion workflows.
* Apply Apache Arrow and columnar data processing.
* Perform data profiling and quality validation.
* Develop SQL transformation workflows.
* Design analytical data models using dimensional modelling principles.
* Explore Microsoft Fabric for cloud-based Data Engineering.
* Produce documented, reproducible, and testable engineering work.

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Python** | Data processing and ingestion |
| **Hugging Face Datasets** | Dataset discovery and loading |
| **Apache Arrow / PyArrow** | Columnar data representation |
| **Pandas** | Data analysis and transformation |
| **SQL** | Data querying and modelling |
| **DuckDB** | Local analytical SQL engine in cloud notebooks |
| **PostgreSQL** | Relational database |
| **Google Colab** | Cloud development environment |
| **Git / GitHub** | Version control and documentation |
| **Microsoft Fabric** | Planned cloud Data Engineering environment |
| **Power BI** | Planned business intelligence layer |

## Dataset

* **Current dataset:** NYC Yellow Taxi — September 2026
* **Hugging Face repository:** https://huggingface.co/datasets/acassano/nyc-yellow-taxi-sept-2026
* **Loading method:** Loaded using the Hugging Face `datasets` library

### Initial Inspection

| Metric | Observed Result |
| :--- | :--- |
| **Records** | 7,752,088 |
| **Columns** | 21 |
| **Dataset splits** | 1 (`train`) |
| **First record pickup date** | `2026-09-01` |

The dataset includes fields relating to:
* Taxi vendors
* Pickup and drop-off timestamps
* Passenger counts
* Trip distances
* Pickup and drop-off locations
* Payment types
* Fare and surcharge amounts
* Total trip amounts

> **Data provenance:** This is currently a third-party Hugging Face dataset. Its relationship to the original NYC TLC publication, licensing, completeness, and provenance still need to be independently verified. The repository name alone is not proof of official origin.

## Architecture

Planned development architecture:

```text
Mobility Data Source
        │
        ▼
Data Ingestion (Python / Arrow)
        │
        ▼
Raw Data Layer
        │
        ▼
Data Quality & Validation
        │
        ▼
Transformation Layer (SQL)
        │
        ▼
Analytical Data Model (Dimensional Modeling)
        │
        ▼
Business Intelligence (Power BI)
