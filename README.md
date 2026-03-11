# F1 Race Prediction

ML pipeline for predicting Formula 1 race outcomes.

## Stack
- **Ingestion**: FastF1 + Ergast API
- **Processing**: PySpark
- **Storage**: PostgreSQL + MinIO
- **Orchestration**: Apache Airflow
- **Models**: XGBoost / scikit-learn
- **Dashboard**: Streamlit

## Prerequisites
- Docker & Docker Compose
- Python 3.10+

## Quick Start

1. **Copy environment file**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` if you need different credentials.

2. **Start services**
   ```bash
   # Core only (PostgreSQL + MinIO)
   docker compose up -d

   # Full stack including Airflow
   docker compose --profile airflow up -d
   ```

3. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Services & Ports
| Service   | Port(s) | Description                    |
|-----------|---------|--------------------------------|
| PostgreSQL| 5432    | Main DB (`f1_prediction`)      |
| MinIO API | 9000    | S3-compatible object storage   |
| MinIO Console | 9001| Web UI for buckets             |
| Airflow   | 8080    | DAG orchestration UI           |

## Airflow
- **URL**: http://localhost:8080
- **Login**: `airflow` / `airflow` (from `.env`)
- **DAGs**: Place `.py` files in the `dags/` folder — they load automatically.
- **Run**: Requires `--profile airflow` when starting compose.

## Project Structure
```
├── dags/           # Airflow DAG definitions
├── .env.example    # Env template — copy to .env
└── ...
```

## Branching Strategy
`feature/*` → `develop` → `main`
