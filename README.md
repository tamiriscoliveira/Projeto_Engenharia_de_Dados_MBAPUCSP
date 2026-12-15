# Data Lake Project

Final project for the Data Lake construction.

# E-commerce Lakehouse with Neon (PostgreSQL) 

Academic project: Sales, delivery, and review analysis using Olist's public dataset (Kaggle).

## Architecture and Concepts

# Why separate data into Bronze, Silver, and Gold layers?

To organize data according to its processing stage: raw, cleaned, and ready for analysis. This approach makes it possible to redo data processing without losing the original data.

# What are fact and dimension tables?

The fact table is the center of the star schema and stores sales-related metrics (price, shipping cost, delivery time, delays, and review scores). Dimension tables provide context: customer, product, seller, and date.

# Why isn't Neon alone a lakehouse?

Because Neon is a PostgreSQL database, whereas a lakehouse also stores files in open formats within separate storage. In this project, the Bronze layer is stored in Parquet format on Google Drive, while the Silver and Gold layers are stored in Neon. This is a simplified implementation; formats such as Delta Lake or Iceberg would be a logical next step.

# Do delivery delays cause lower review scores?

The data shows only an association: delayed orders have an average review score of approximately 2.3, compared to 4.3 for on-time deliveries. To establish causation, other factors, such as product or seller-related issues, would need to be ruled out.


# Technologies
Google Colab, Python, DuckDB, Neon PostgreSQL, Matplotlib.

# How to Run
1. Downloaded the Olist dataset and placed the CSV files in lakehouse-mbapucsp/raw on Google Drive.
2. Created the schemas in Neon: CREATE SCHEMA silver; CREATE SCHEMA gold;
3. Created the NEON_URL secret in Google Colab.
4. Executed the notebook from top to bottom.

# Key Findings
- São Paulo (SP) leads in sales.
- Average delivery time ranges from approximately 9 days (SP) to 29 days (RR).
- Average review score: approximately 4.3 for on-time deliveries and 2.3 for delayed deliveries.

## Team Members

| Name | Student ID (RA) |
|---|---|
| Gabriel Renato Silva de Carvalho  | 00376591 |
| Tamiris Coutinho de Oliveira      | 00374724 |

## Curso: MBA em Engenharia de Dados - PUC-SP
- Disciplina: Engenharia de Dados
- Professor(a): Daniel de Souza Carvalho
