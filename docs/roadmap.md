# Project Roadmap: SEC EDGAR Financial Data Pipeline

## v1 — Financial Data Pipeline & Analytics

**Objective:** Build a reproducible end-to-end pipeline that ingests, validates, transforms, and models SEC financial data for company performance analysis.

### 0. Project Setup
- [x] Python 3.12, uv, Git repository, .gitignore

### 1. Requirements & Data Modeling
- [ ] Define target companies, financial metrics, and historical coverage
- [ ] Define table grain and business keys
- [ ] Define XBRL metric mapping and fiscal period rules

### 2. Bronze — Data Ingestion
- [ ] SEC EDGAR API ingestion with retries, timeouts, and rate limiting
- [ ] Preserve raw JSON with ingestion metadata and logging
- [ ] Implement idempotent ingestion and change detection

### 3. Silver — Data Normalization
- [ ] Normalize financial facts, metrics, and units
- [ ] Preserve historical filing versions
- [ ] Normalize fiscal periods and validate data quality

### 4. Gold — Analytics Engineering (dbt)
- [ ] Build staging, fact, and dimension models
- [ ] Latest-version selection, YTD-to-quarter conversion, Q4 derivation
- [ ] YoY growth, profitability metrics, and peer benchmarks
- [ ] dbt data tests and financial reconciliation checks

### 5. Testing & CI
- [ ] Python unit tests with reusable fixtures
- [ ] GitHub Actions without live SEC API calls

### 6. Business Intelligence
- [ ] Power BI dashboard on Parquet exports
- [ ] Dashboard screenshots and sample outputs

### 7. Documentation
- [ ] README with setup instructions and architecture diagram
- [ ] Data dictionary, business rules, and known limitations

## v2 — Pipeline Orchestration
- [ ] Docker and Apache Airflow with scheduled runs
- [ ] Retries, historical backfills, and failure handling
- [ ] Validate pipeline recovery and repeatability

## v3 — Potential Extensions
- [ ] Cloud data warehouse (Snowflake or BigQuery)
- [ ] Point-in-time financial reporting
- [ ] Additional metrics and industries
- [ ] FRED macroeconomic data

## Technology Stack

| Layer | Technology |
|---|---|
| Data Source | SEC EDGAR API |
| Ingestion | Python |
| Storage & Processing | DuckDB, Parquet |
| Transformation | SQL, dbt |
| Orchestration (v2) | Apache Airflow, Docker |
| Testing | pytest, dbt tests |
| CI | GitHub Actions |
| Visualization | Power BI |
| Dependency Management | uv |