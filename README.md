<div align="center">
  <img src="assets/what-is-data-engineering.jpg" alt="Engineer the flow: data engineering from raw data to real-world impact" width="900">
</div>

<div align="center">

### Engineer the flow. Build data systems that scale.

Master the journey from raw data to real-world impact through 31 modules in programming, pipelines, big data, cloud platforms, and production engineering.

</div>

---

## About this roadmap

This repository presents a **31-module Data Engineering learning path** based on the [Data Engineering Syllabus](Data%20Engineering%20Syllabus.pdf). It progresses from programming and databases to distributed processing, cloud platforms, production practices, and portfolio-ready projects.

> **Repository scope:** This is a curriculum guide, not a software package. The syllabus PDF is the source for module topics and suggested tools; practice ideas below are learning recommendations, not existing project implementations.

## At a glance

| Learning stage | What you will build confidence in | Modules |
| --- | --- | --- |
| **1 · Foundations** | Python, data processing, SQL, database design, and developer tools | 1–5 |
| **2 · Core Engineering** | Ingestion, ETL/ELT, warehousing, Hadoop, Spark, and streaming | 6–11 |
| **3 · Cloud Engineering** | AWS, Azure, GCP, cloud integration, security, and monitoring | 12–17 |
| **4 · Production Practices** | Orchestration, analytics engineering, lakehouses, governance, and deployment | 18–24 |
| **5 · Applied Projects** | End-to-end batch, big-data, streaming, cloud, and production work | 25–31 |

### The journey

**Code → model → ingest → transform → store → orchestrate → observe → deploy**

By the end, you should be able to explain how data moves through a platform, choose appropriate processing patterns, build and validate pipelines, and discuss reliability and operational trade-offs.

## Curriculum: all 31 modules

### Stage 1 · Data Engineering Foundations

Build the everyday skills used to write data code, query databases, and collaborate on engineering work.

#### 01 · Python Programming
**Learn:** Python fundamentals, functions, data structures, object-oriented programming, exception handling, and file handling.  
**Practice:** Write a small command-line program that reads a file, validates its contents, handles errors, and produces a clear result.  
**Tools:** Python, VS Code

#### 02 · Advanced Python & Data Processing
**Learn:** Use Pandas and NumPy for data manipulation; clean and transform data; work with CSV and JSON; connect to APIs.  
**Practice:** Load a dataset, inspect and clean it, apply transformations, and export a consistent output.  
**Tools:** Pandas, NumPy, Jupyter

#### 03 · Advanced SQL & Databases
**Learn:** Compose joins, CTEs, and window functions; understand stored procedures, indexing, and query optimization.  
**Practice:** Answer analytical questions with SQL and compare query plans or indexing choices where supported.  
**Tools:** PostgreSQL, MySQL

#### 04 · Data Modeling & Database Design
**Learn:** The syllabus names data modeling and database design, but does not provide a detailed topic list for this module.  
**Practice suggestion:** Sketch entities and relationships in Draw.io, then implement a small relational schema in PostgreSQL. Confirm the scope with the course instructor or materials.  
**Tools:** Draw.io, PostgreSQL

#### 05 · Linux, Git & Version Control
**Learn:** Linux commands, Bash scripting, automation, Git branches, merges, and version control workflows.  
**Practice:** Track a small data task in Git, make a feature branch, and document a repeatable shell workflow.  
**Tools:** Linux, Bash, Git, GitHub

### Stage 2 · Core Data Engineering

Turn scripts and queries into repeatable data movement and processing patterns.

#### 06 · ETL & ELT Pipeline Development
**Learn:** ETL architecture, extraction, transformation, loading, incremental loads, and change data capture (CDC).  
**Practice:** Design a pipeline flow and implement a repeatable load that can process new or changed records.  
**Tools:** Python, SQL

#### 07 · Data Ingestion & Integration
**Learn:** REST APIs, batch ingestion, data migration, JSON processing, and data validation.  
**Practice:** Retrieve API data, handle its response format, validate required fields, and store a batch safely.  
**Tools:** Python Requests, Postman

#### 08 · Data Warehousing
**Learn:** OLTP and OLAP workloads, warehouse architecture, dimensional modeling, and slowly changing dimensions (SCD).  
**Practice:** Model a business process for analytics and describe how the model handles changes to descriptive attributes.  
**Tools:** Snowflake, Redshift

#### 09 · Big Data Engineering
**Learn:** Big data concepts and Hadoop architecture, including HDFS, MapReduce, and YARN.  
**Practice:** Diagram how distributed storage and resource management support a large batch workload.  
**Tools:** Hadoop, HDFS

#### 10 · Big Data Processing
**Learn:** Spark architecture, RDDs, DataFrames, Spark SQL, transformations, partitioning, and optimization.  
**Practice:** Transform a dataset with PySpark and explain how partitioning affects the job.  
**Tools:** Apache Spark, PySpark

#### 11 · Real-Time Data Streaming
**Learn:** Kafka architecture, producers, consumers, topics, partitions, and stream processing.  
**Practice:** Map a small event flow from producer through topic to consumer, including how events are grouped.  
**Tools:** Apache Kafka, Spark Streaming

### Stage 3 · Cloud Data Engineering

Apply the core patterns to managed storage, processing, and analytical services across cloud providers.

#### 12 · AWS Data Engineering
**Learn:** Cloud storage, ingestion, ETL processing, serverless computing, and data warehousing on AWS.  
**Practice:** Draw a flow connecting object storage, a processing step, and an analytical warehouse.  
**Tools:** S3, Glue, Lambda, Redshift

#### 13 · Azure Data Engineering
**Learn:** Cloud storage, ETL pipelines, data integration, Spark processing, and analytics in Azure.  
**Practice:** Outline a pipeline from cloud storage through transformation to an analytics destination.  
**Tools:** Azure Data Factory (ADF), ADLS Gen2, Databricks, Synapse

#### 14 · GCP Data Engineering
**Learn:** Cloud storage, ingestion, batch processing, streaming, and data warehousing on Google Cloud.  
**Practice:** Map a data flow using storage, a processing service, and an analytical destination.  
**Tools:** Google Cloud Storage (GCS), BigQuery, Dataflow, Pub/Sub

#### 15 · Cloud Data Warehousing
**Learn:** Warehouse architecture, data loading, SQL analytics, partitioning, and optimization across cloud warehouses.  
**Practice:** Design a table layout for an analytical workload and explain how partitioning can support it.  
**Tools:** Redshift, Synapse, BigQuery

#### 16 · Cloud Data Integration
**Learn:** Cloud ETL, data migration, pipeline automation, and cross-platform integration.  
**Practice:** Document how data is transferred and transformed between two services or platforms.  
**Tools:** AWS Glue, Azure Data Factory, Dataflow

#### 17 · Cloud Security & Monitoring
**Learn:** IAM, access control, encryption, logging, monitoring, and cost optimization.  
**Practice:** Create a review checklist covering access, encryption, operational signals, and cost visibility for a pipeline.  
**Tools:** AWS IAM, CloudWatch, Azure Monitor, GCP IAM

### Stage 4 · Production-Ready Data Engineering

Modules 18–24 are grouped here to make the progression easier to follow; the source syllabus lists these modules but omits a Level 4 heading.

#### 18 · Workflow Orchestration
**Learn:** DAGs, scheduling, dependencies, retries, backfilling, and monitoring.  
**Practice:** Represent a multi-step pipeline as a DAG and define what should happen when a task fails or needs to be rerun.  
**Tools:** Apache Airflow, Prefect

#### 19 · Data Transformation & Analytics Engineering
**Learn:** ELT, data models, incremental models, testing, documentation, and data lineage.  
**Practice:** Organize transformations into understandable models and specify tests and documentation for them.  
**Tools:** dbt, SQL

#### 20 · Data Lakehouse Architecture
**Learn:** Medallion architecture (Bronze, Silver, Gold), ACID transactions, and schema evolution.  
**Practice:** Place raw, cleaned, and curated data into the appropriate medallion layers and explain the transitions.  
**Tools:** Databricks, Delta Lake, Iceberg

#### 21 · Advanced Streaming
**Learn:** Event-driven architecture, real-time processing, fault tolerance, and stream optimization.  
**Practice:** Trace an event through a streaming design and identify how the system should handle processing interruptions.  
**Tools:** Kafka, Flink

#### 22 · Data Quality & Governance
**Learn:** Data validation, profiling, observability, metadata, lineage, and data security.  
**Practice:** Define quality checks and describe how a data issue would be detected, traced, and communicated.  
**Tools:** Great Expectations, Soda, OpenMetadata

#### 23 · DevOps & CI/CD
**Learn:** Containerization, automated testing, deployment, and pipeline integration.  
**Practice:** Outline a change workflow that tests pipeline code before deployment.  
**Tools:** Docker, Jenkins, GitHub Actions

#### 24 · Infrastructure & Deployment
**Learn:** Infrastructure as code, container orchestration, cloud provisioning, and deployment.  
**Practice:** Document which infrastructure a pipeline needs and how its configuration would be versioned.  
**Tools:** Kubernetes, Terraform

### Stage 5 · Industry Projects & Production Implementation

Use the preceding skills together. Treat each item as a project brief: document the design, data flow, validation, and operational decisions—not just the final output.

#### 25 · End-to-End ETL Project
**Build:** An API-to-database pipeline with extraction, transformation, validation, loading, and scheduling.  
**Show:** A documented flow, repeatable load, validation approach, and schedule.  
**Tools:** Python, SQL, Airflow

#### 26 · Big Data Processing Project
**Build:** A large-dataset processing workflow using Spark transformations and optimization.  
**Show:** The transformation steps and the reasoning behind an optimization choice.  
**Tools:** Hadoop, Spark, PySpark

#### 27 · Real-Time Streaming Project
**Build:** An event-ingestion and processing flow that produces real-time analytical results.  
**Show:** The event path, processing logic, and a sample analytical output.  
**Tools:** Kafka, Spark Streaming

#### 28 · AWS Data Engineering Project
**Build:** A cloud workflow connecting ingestion, ETL, storage, and a warehouse.  
**Show:** A service diagram and the movement of data between the project components.  
**Tools:** S3, Glue, Redshift

#### 29 · Azure Data Engineering Project
**Build:** A cloud data-integration and transformation workflow that loads a warehouse destination.  
**Show:** The integration flow and the role of each selected service.  
**Tools:** ADF, ADLS, Databricks

#### 30 · GCP Data Engineering Project
**Build:** A cloud workflow combining ingestion, streaming, transformation, and analytics.  
**Show:** A service diagram and an explanation of the data path.  
**Tools:** BigQuery, Dataflow, Pub/Sub

#### 31 · Production Deployment & Interview Preparation
**Prepare:** Practice CI/CD, monitoring, troubleshooting, performance optimization, and project documentation.  
**Show:** A polished project walkthrough that explains architecture, trade-offs, failures handled, and improvements.  
**Tools:** GitHub, Docker, Jenkins, cloud platforms

## Suggested study workflow

1. **Learn one concept at a time.** Keep a short note of the problem it solves and the trade-offs it introduces.
2. **Practice with small data first.** Make the transformation correct and repeatable before increasing volume.
3. **Validate every stage.** Check inputs, outputs, record counts, and important assumptions.
4. **Build in layers.** Combine modules into a pipeline only after understanding each component.
5. **Document as you go.** Record the architecture, setup, data flow, and operational choices for every project.
6. **Keep cloud usage intentional.** Use the platform and services required by a project; the syllabus lists alternatives, not a requirement to use them all at once.

## Portfolio checklist

For each project, aim to include:

- A concise problem statement and architecture or data-flow diagram.
- Source, destination, and transformation descriptions.
- Validation or data-quality checks.
- Setup and run instructions, including configuration requirements.
- Notes on failure handling, monitoring, and performance trade-offs.
- A short summary of what you would improve next.

## Source and syllabus notes

The module names, topics, and tool lists are based on [Data Engineering Syllabus](Data%20Engineering%20Syllabus.pdf). The source does not specify a detailed topic breakdown for Module 4 and omits the Level 4 heading; those gaps are called out above. Suggested practices and project evidence are included to make the roadmap easier to apply.
