# Project plan: SEC EDGAR financial data pipeline

Estimated effort for v1: ~70 hours (range 60–90).

## v1 — portfolio-ready (AE focus)
- [x] 0. Environment: uv, Python 3.12, project structure, .gitignore (3h)
- [ ] 1. Python warm-up in sandbox (8h)
- [ ] 2. Requirements: companies, metrics, grain of each table (4h)
- [ ] 3. Bronze: SEC ingestion script with retries, rate limit, logging (12h)
- [ ] 4. Silver: normalized facts, all filing versions kept (12h)
- [ ] 5. Gold (dbt): latest-version view, Q4 derivation, YoY, peer median, tests (18h)
- [ ] 6. CI: GitHub Actions on saved sample data, no live SEC calls (4h)
- [ ] 7. Power BI dashboard (6h)
- [ ] 8. README, architecture diagram, data dictionary (4h)

## v2 — DE focus
- [ ] Airflow in Docker, scheduled runs

## Open questions
- Cloud warehouse (Snowflake / BigQuery) — decide at step 5
- FRED macro data — optional, first to cut