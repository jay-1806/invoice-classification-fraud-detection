```markdown
# Invoice Classification & Fraud Detection

Automate invoice categorization and flag anomalous invoices for potential fraud. Includes ETL utilities and a reviewer workflow UI.

## Highlights
- **Classification:** scikit-learn model (linear/SVM or tree-based) with strong precision/recall.
- **Anomaly Detection:** Isolation Forest for outlier scoring with reviewer thresholds.
- **ETL:** Pandas + SQL loaders; handles CSV/JSON (PDF OCR hook provided).
- **App:** Streamlit review queue with approve/reject actions and audit logs.

## Tech Stack
Python, scikit-learn, Pandas, SQLAlchemy/SQLite or Postgres, Streamlit, PyPDF/OCR hook, Docker

## Data & Evaluation
- Labeled invoice samples for supervised training; holdout evaluation with precision/recall/F1.
- Anomaly detection assessed via manual review set and alert hit-rate.

## Project Structure
invoice-classification-fraud-detection/
├─ app/
│ ├─ 1_Dashboard.py
├─ src/
│ └─ anomaly/
│ ├─ fit_iforest.py
│ └─ score.py
├─ configs/
│ ├─ model.yaml
│ └─ thresholds.yaml
├─ db/
│ ├─ init.sql # schema for invoices + review decisions
│ └─ seed/ # sample seeds
├─ tests/
│ ├─ test_etl.py
│ └─ test_models.py
├─ requirements.txt
└─ README.md
