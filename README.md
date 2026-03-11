# F1 Race Prediction

ML pipeline for predicting Formula 1 race outcomes.

## Stack
- **Ingestion**: FastF1 + Ergast API
- **Processing**: PySpark
- **Storage**: PostgreSQL + MinIO
- **Orchestration**: Apache Airflow
- **Models**: XGBoost / scikit-learn
- **Dashboard**: Streamlit

## Quick Start
```bash
docker compose up -d
pip install fastf1 pandas pyspark xgboost scikit-learn streamlit pydantic

or 

python -m pip install fastf1 pandas pyspark xgboost scikit-learn streamlit pydantic
```

## Branching Strategy
`feature/*` → `develop` → `main`
