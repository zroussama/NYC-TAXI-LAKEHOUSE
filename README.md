Mobility Data Platform

A hands-on Data Engineering project focused on urban mobility analytics, data ingestion, data quality, and analytical engineering.

The objective is to build a reproducible data platform from raw mobility records to structured, analytics-ready datasets, progressively applying modern Data Engineering practices.

Project Overview

Urban mobility generates large volumes of operational data. Turning these records into reliable business intelligence requires more than dashboards: it requires robust ingestion, data validation, transformation, storage, and documentation.

This project explores that engineering lifecycle using NYC Yellow Taxi trip data.

Current development environment: Android phone, Google Colab, Hugging Face and GitHub.

Objectives

- Explore and understand real-world mobility datasets.
- Build Python-based data ingestion workflows.
- Apply Apache Arrow and columnar data processing.
- Perform data profiling and quality validation.
- Develop SQL transformation workflows.
- Design analytical data models using dimensional modelling principles.
- Explore Microsoft Fabric for cloud-based Data Engineering.
- Produce documented, reproducible and testable engineering work.

Technology Stack

Technology| Purpose
Python| Data processing and ingestion
Hugging Face Datasets| Dataset discovery and loading
Apache Arrow / PyArrow| Columnar data representation
Pandas| Data analysis and transformation
SQL| Data querying and modelling
DuckDB| Local analytical SQL engine in cloud notebooks
PostgreSQL| Relational database
Google Colab| Cloud development environment
Git / GitHub| Version control and documentation
Microsoft Fabric| Planned cloud Data Engineering environment
Power BI| Planned business intelligence layer

Dataset

Current dataset: NYC Yellow Taxi — September 2026.

Hugging Face repository:
https://huggingface.co/datasets/acassano/nyc-yellow-taxi-sept-2026

The dataset was loaded using the Hugging Face "datasets" library.

Initial inspection

Metric| Observed result
Records| 7,752,088
Columns| 21
Dataset splits| 1 ("train")
First record pickup date| 2026-09-01

The dataset includes fields relating to:

- Taxi vendors
- Pickup and drop-off timestamps
- Passenger counts
- Trip distances
- Pickup and drop-off locations
- Payment types
- Fare and surcharge amounts
- Total trip amounts

Data provenance: This is currently a third-party Hugging Face dataset. Its relationship to the original NYC TLC publication, licensing, completeness and provenance still need to be independently verified. The repository name alone is not proof of official origin.

Architecture

Planned development architecture:

Mobility Data Source
        |
        v
Data Ingestion
   Python / Arrow
        |
        v
Raw Data Layer
        |
        v
Data Quality & Validation
        |
        v
Transformation Layer
      SQL
        |
        v
Analytical Data Model
  Dimensional Modeling
        |
        v
Business Intelligence
     Power BI

The initial development and experimentation take place in Google Colab. The architecture will progressively evolve toward PostgreSQL and Microsoft Fabric.

Development Roadmap

Phase 1 — Data Exploration

- [x] Create Google Colab notebook
- [x] Install Hugging Face Datasets, Pandas and PyArrow
- [x] Load the mobility dataset
- [x] Inspect dataset structure
- [x] Retrieve column names
- [x] Inspect an individual record
- [ ] Inspect the complete schema
- [ ] Calculate null counts using Apache Arrow
- [ ] Investigate missing values and suspicious records
- [ ] Document data-quality findings

Phase 2 — Data Ingestion Engineering

- [ ] Design a repeatable ingestion workflow
- [ ] Define source metadata and ingestion tracking
- [ ] Implement ingestion logic
- [ ] Validate record counts
- [ ] Implement failure handling
- [ ] Test repeatability and idempotency

Phase 3 — Data Transformation

- [ ] Define data-quality rules
- [ ] Clean and standardize records
- [ ] Develop SQL transformations
- [ ] Design analytical tables
- [ ] Apply dimensional modelling principles

Phase 4 — Cloud Data Engineering

- [ ] Explore Microsoft Fabric
- [ ] Implement a Lakehouse
- [ ] Build data pipelines
- [ ] Explore incremental processing
- [ ] Integrate Power BI

Phase 5 — Analytics

- [ ] Analyze mobility demand
- [ ] Investigate trip duration and distance
- [ ] Explore geographic mobility patterns
- [ ] Build operational performance indicators
- [ ] Develop an interactive analytics dashboard

Repository Structure

mobility-data-platform/
│
├── notebooks/
│   └── mobility_sprint01_data_investigation.ipynb
│
├── src/
│   └── ingestion/
│
├── sql/
│   ├── profiling/
│   └── transformations/
│
├── tests/
│
├── docs/
│   ├── data_dictionary.md
│   └── data_quality_report.md
│
├── README.md
└── .gitignore

Engineering Principles

This project follows a practical, evidence-driven learning approach:

- Understand the data before transforming it.
- Preserve raw source records.
- Never silently discard suspicious records.
- Make data-quality rules explicit and testable.
- Prefer reproducible workflows over manual operations.
- Document assumptions, limitations and technical decisions.
- Validate results instead of trusting successful execution alone.

Learning Approach

The implementation is developed hands-on. AI tools are used for technical explanations, research, debugging guidance and code review, while implementation decisions and coding exercises remain part of the learning process.

The objective is not simply to produce a working pipeline, but to understand the engineering decisions behind it.

Project Status

Status: In development — Sprint 01: Data Exploration.

This repository is an evolving practical portfolio project. Architecture, implementation and documentation will be updated as each development milestone is completed.

---

Built as part of a hands-on journey into modern Data Engineering.