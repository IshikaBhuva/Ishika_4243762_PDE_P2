# Data Engineering Batch Processing System for E-Commerce Analytics

## Project Overview

This project implements a **scalable, modular, and batch-processing data engineering pipeline** designed for large-scale e-commerce analytics. The system processes over **1 million records** from a Kaggle dataset and transforms raw transactional data into structured, analytics-ready outputs.

The architecture follows **microservices principles**, ensuring separation of concerns across ingestion, processing, aggregation, and data serving layers. The system is built using Python, Pandas, and SQLite, and is designed for reproducibility and extensibility using Docker and version control.

---

## Objectives

- Build a **batch-processing data pipeline** for large-scale e-commerce data
- Implement **data ingestion, cleaning, transformation, and aggregation**
- Store processed data in structured formats for analytics and machine learning
- Ensure **modularity, scalability, and maintainability**
- Apply **data engineering best practices** including logging and environment configuration

---

## System Architecture

The system is divided into the following microservices:

1. **Ingestion Service**
   - Loads raw CSV dataset
   - Performs basic validation and data ingestion

2. **Processing Service**
   - Cleans and transforms data using Pandas
   - Handles missing values and standardizes formats

3. **Aggregation Service**
   - Computes business KPIs:
     - Monthly sales
     - Top products
     - Customer summaries

4. **Serving Service**
   - Stores final processed data into SQLite database
   - Enables structured querying for analytics

---

## Project Structure


data-engineering-system/
│
├── data/
│ ├── raw/ # Raw dataset (1M+ records)
│ ├── processed/ # Cleaned data (Parquet)
│ └── aggregated/ # KPI outputs (CSV files)
│
├── database/
│ └── ecommerce.db # SQLite database
│
├── ingestion_service/
│ └── ingest.py
│
├── processing_service/
│ └── process.py
│
├── aggregation_service/
│ └── aggregate.py
│
├── serving_service/
│ └── serve.py
│
├── scheduler_service/
│ └── run_pipeline.sh
│
├── logs/
│ └── pipeline.log
│
├── requirements.txt
├── docker-compose.yml
└── README.md


---

## Technologies Used

- Python 3.11
- Pandas
- PyArrow
- SQLite
- Docker (for containerization)
- VS Code
- Kaggle Dataset (1M+ records)

---

## Dataset Information

- Source: Kaggle E-commerce Dataset
- Size: 1,000,000+ records
- Type: Transactional e-commerce data
- Features include:
  - Order details
  - Customer information
  - Product categories
  - Sales and revenue metrics
  - Time-based attributes

---

## How to Run the Project (Local Setup)

### 1. Create Virtual Environment
```bash
python -m venv venv
2. Activate Environment
venv\Scripts\activate
3. Install Dependencies
pip install -r requirements.txt
4. Run Pipeline Step-by-Step
python ingestion_service/ingest.py
python processing_service/process.py
python aggregation_service/aggregate.py
python serving_service/serve.py
# Output Generated

After execution, the system produces:

Cleaned dataset (Parquet format)
Aggregated analytics:
Monthly sales report
Top products analysis
Customer summary report
SQLite database (ecommerce.db) for querying results
Execution logs (pipeline.log)
# Key Features
Modular microservices architecture
Batch-processing pipeline design
Data validation and cleaning
Scalable structure (Docker-ready)
Logging and monitoring support
Reproducible environment setup
# Architecture Highlights
Data ingestion → raw storage → processing → aggregation → serving
Designed for quarterly batch execution
Optimized for machine learning and business analytics use cases
# Limitations
Currently runs in single-node local environment
No real-time streaming support
Docker execution may depend on system virtualization support
# Future Improvements
Integration with Apache Spark for distributed processing
Kafka-based real-time data ingestion pipeline
Cloud deployment (AWS / Azure)
Data warehouse integration (Snowflake / BigQuery)
CI/CD pipeline automation
# Author

Student Project – Data Engineering Portfolio
Course: Data Engineering (DLMDSEDE02)

# License

This project is for academic purposes only.

# Acknowledgement

This project demonstrates a complete end-to-end batch data engineering pipeline following modern data engineering principles including modularity, reproducibility, and scalable architecture design.