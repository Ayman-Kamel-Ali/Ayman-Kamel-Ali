# Ayman Kamel

**Data Engineer** — Cairo, Egypt

I build batch and streaming data pipelines: Spark jobs, Airflow orchestration, dbt models, and warehouse layers people can query. I finished a nine-month Data Management diploma at ITI, and I'm open to Data Engineer and Forward Deployed Engineer roles.

## Projects

### TeleFlow — CDR analytics pipeline
[github.com/Ayman-Kamel-Ali/teleflow](https://github.com/Ayman-Kamel-Ali/teleflow)

My own project, end to end. It generates a week of simulated Egyptian call detail records (500K records a day, 3.5M rows for the backfill), lands them as partitioned Parquet through Spark bronze and silver jobs that deduplicate on call ID, validate nulls and enum values, and enrich operator, city and call category. A psycopg2 loader moves silver into PostgreSQL, and four dbt marts on top of it cover subscriber daily usage, cell tower hourly load, drop rate by tower, and Wangiri fraud routes, with not_null, unique and accepted_values tests. A 7-task Airflow DAG with backfill enabled runs the whole thing, and the stack comes up with `docker compose up -d --build`.

Stack: PySpark, Airflow, dbt, PostgreSQL, Docker.

### TidaLine — maritime and seismic data platform
[github.com/Ayman-Kamel-Ali/TidaLine-Maritime-and-Seismic-Data-Pipeline](https://github.com/Ayman-Kamel-Ali/TidaLine-Maritime-and-Seismic-Data-Pipeline)

Team project with four people, our ITI graduation project. I built the streaming ODS and archive layer: PySpark Structured Streaming jobs that merge Debezium CDC events from Kafka into Snowflake, and a batch job that archives the ODS into HDFS for long-term storage.

Stack: Kafka, Debezium, PySpark, Snowflake, HDFS and Hive.

### FastFeastETL — food delivery ETL
[github.com/Ayman-Kamel-Ali/FastFeastETL](https://github.com/Ayman-Kamel-Ali/FastFeastETL)

Team project. I owned the validation and quarantine layer: configuration-driven schema, record and referential validators that run in memory before any database write, a fault handler that writes rejected rows to quarantine instead of failing the run, and SHA-256 hashing of PII columns before load.

Stack: Python, PostgreSQL.

## Stack
Python, SQL, PySpark, Apache Airflow, dbt, Apache Kafka, Debezium, Snowflake, PostgreSQL, Docker, Git.

## Certifications
- AWS Certified Data Engineer – Associate (DEA-C01), October 2026
- Microsoft Certified: Fabric Data Engineer Associate (DP-700), February 2026
- AWS Certified Cloud Practitioner (CLF-C02), January 2026
- Astronomer Certification for Apache Airflow, December 2025

## Contact
Email: aymankamel675@gmail.com
LinkedIn: [linkedin.com/in/ayman-kamel-de](https://linkedin.com/in/ayman-kamel-de)
GitHub: [github.com/Ayman-Kamel-Ali](https://github.com/Ayman-Kamel-Ali)
