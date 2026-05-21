# 🚀 CryptoPulse

> **End-to-end data engineering pipeline** for cryptocurrency market data.  
> Built as a learning-by-doing project to master modern data engineering tools and practices.

[![Status](https://img.shields.io/badge/status-in_progress-yellow)](https://github.com/Blancreyes/cryptopulse)
[![Python](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/downloads/release/python-31210/)

---

## 📖 About the project

CryptoPulse is a progressive data engineering project that ingests, transforms, models, and orchestrates cryptocurrency market data from public APIs (starting with [CoinGecko](https://www.coingecko.com/en/api)). It's designed to grow in complexity through 10 phases, each introducing a new layer of the modern data stack: from a basic ETL with SQLite, through dimensional modeling and orchestration, to a production-grade pipeline running on cloud infrastructure.

This repo is built as part of a 10-month, hands-on data engineering bootcamp aimed at landing a junior/mid-level Data Engineer role in remote international markets.

## 🛠️ Tech stack (target)

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| SQL databases | SQLite, PostgreSQL |
| NoSQL | MongoDB |
| Data warehouse | Snowflake (cloud) |
| Orchestration | Airflow |
| Transformation | dbt |
| Processing at scale | PySpark |
| Cloud | AWS (S3, Lambda, Glue, Athena) |
| Quality | Great Expectations, pytest |
| DevOps | Docker, Git, GitHub Actions |

> Not all of these are implemented yet — see the roadmap below.

## 📂 Project structure

## 🚀 Getting started

### Prerequisites
- Python 3.12+
- Git

### Setup

```bash
# Clone the repo
git clone https://github.com/Blancreyes/cryptopulse.git
cd cryptopulse

# Create a virtual environment (Windows)
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

# Or on macOS / Linux
python3.12 -m venv .venv
source .venv/bin/activate

# Install dependencies (will be added in Phase 1)
pip install -r requirements.txt
```

## 🗺️ Roadmap

- [x] **Phase 0** — Project scaffolding and tooling setup
- [ ] **Phase 1** — Classic ETL: CoinGecko API → Pandas → SQLite
- [ ] **Phase 2** — ELT with MongoDB (raw layer, schema-on-read)
- [ ] **Phase 3** — Dimensional modeling (star schema, SCD2)
- [ ] **Phase 4** — Orchestration (APScheduler → Prefect)
- [ ] **Phase 5** — Data quality (Great Expectations)
- [ ] **Phase 6** — Historical loads, backfill, partitioning
- [ ] **Phase 7** — Analytics layer (views, KPIs, data marts)
- [ ] **Phase 8** — Containerization with Docker
- [ ] **Phase 9** — Orchestration with Airflow
- [ ] **Phase 10** — Transformations with dbt + Snowflake

## 📓 Learning journey

Each week of progress is documented in [`JOURNAL.md`](./JOURNAL.md): what was built, key learnings, what was hard, and open questions. Building in public, with full transparency about the learning process.

## 👤 Author

**Luis José Blanco Reyes**  
GitHub: [@Blancreyes](https://github.com/Blancreyes)

---

*Project under active development. Last updated: May 2026.*

