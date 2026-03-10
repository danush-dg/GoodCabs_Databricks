# GoodCabs_Databricks

## 🚕 End to End Data Engineering Project using Databricks Free Edition | Spark Declarative Pipelines

---

## Project Overview

This project demonstrates building a complete **end-to-end data engineering pipeline** using:

- Databricks Free Edition  
- Apache Spark  
- Delta Lake  
- Lakeflow Spark Declarative Pipelines (SDP)  
- AWS S3  

The use case is modeled around a **transportation domain**, where raw trip and city data are ingested, transformed, and prepared into analytics-ready datasets using modern data engineering best practices.

The project simulates a real-world enterprise scenario where regional managers require reliable, incremental, and governed access to city-level analytics.

---

## 1️⃣ Introduction & Stakeholder Context

### Business Problem

Regional managers need accurate and timely city-level analytics. Existing manual exports and loosely managed transformations result in:

- Delayed reporting  
- Inconsistent datasets  
- Increased manual effort  
- Reduced trust in data  

### Project Goals

- Build a resilient, incremental ETL pipeline  
- Use **Databricks Free Edition (no paid tier required)**  
- Implement Medallion Architecture  
- Demonstrate declarative pipeline best practices  
- Enable governance and access control  

---

## 2️⃣ Technical Architecture

The project follows the **Medallion Architecture** pattern:

| Layer   | Purpose |
|----------|----------|
| Bronze  | Raw ingested data with metadata |
| Silver  | Cleaned, validated, curated data |
| Gold    | BI-ready, denormalized datasets |

### Data Flow



This layered approach ensures:

- Data traceability  
- Quality control  
- Incremental processing  
- Scalability  

---

## 3️⃣ Databricks Free Edition Setup

Steps performed:

1. Sign up for Databricks Free Edition  
2. Create catalog and schemas (Bronze, Silver, Gold)  
3. Connect Databricks to AWS S3  
4. Configure Unity Catalog  
5. Set up pipeline execution environment  

Databricks acts as the orchestration and processing engine, integrating storage and compute seamlessly.

---

## 4️⃣ Spark Declarative Pipelines (SDP)

This project uses **Lakeflow Spark Declarative Pipelines**, which differ from traditional Spark jobs.

### Imperative Pipelines
- You define every processing step
- Manual orchestration
- Manual MERGE / CDC logic
- Higher code complexity

### Declarative Pipelines
- You declare *what* should happen
- Spark handles execution strategy
- Automatic dependency resolution
- Built-in incremental processing
- Integrated batch and streaming support

Benefits:
- Less boilerplate code
- Automatic retries
- Cleaner dependency graph
- Easier maintenance

---

## 5️⃣ Bronze Layer – Raw Ingestion

### City Table

- Raw CSV ingestion from S3
- Metadata added:
  - Source file name
  - Ingestion timestamp
- Stored as Delta table
- Supports corrupt record handling

### Trips Table

- Ingested using streaming read
- Autoloader-based file detection
- Incremental file processing
- Change Data Feed enabled

Purpose:
- Preserve raw data
- Capture ingestion lineage
- Enable incremental downstream processing

---

## 6️⃣ Silver Layer – Data Transformation

The Silver layer standardizes and validates data.

### City Silver Table

- Standardized city identifiers
- Cleaned attributes
- Additional processing timestamps

### Trips Silver Table

- Renamed business columns
- Applied validation rules (rating ranges)
- Implemented Auto CDC flow
- Upsert logic without manual MERGE

### Calendar Dimension Table

- Generated programmatically
- Includes:
  - Date key
  - Month, Quarter
  - Weekday/Weekend flags
  - Holiday indicators

This enables time-based analytics.

---

## 7️⃣ Gold Layer – BI-Ready Outputs

The Gold layer produces analytics-ready datasets.

### Fact Trips (Denormalized)

- Joined:
  - Trips (Silver)
  - City (Silver)
  - Calendar (Silver)
- Includes:
  - Revenue metrics
  - Ratings
  - Date attributes
  - City details

### Region-Specific Views

Created separate views per city for regional managers:

- Filtered datasets
- Secure data exposure
- BI-ready structure

These views are directly consumable by dashboards and analytics tools.

---

## 8️⃣ Incremental Data Processing

The pipeline demonstrates:

- Continuous pipeline mode
- Detection of new files
- Processing only updated records
- No full reprocessing required

Autoloader + CDC ensures:

- Efficiency
- Lower compute usage
- Real-time data readiness

---

## 9️⃣ Access Management & Governance

Implemented basic governance using Unity Catalog:

- User creation
- Group-based role management
- Role-Based Access Control (RBAC)
- Table-level permissions

Regional managers receive access only to their city-specific Gold views.

This ensures:
- Data security
- Separation of concerns
- Production-ready governance patterns

---

## 🔟 Benefits of Spark Declarative Pipelines

✔ Simplified pipeline authoring  
✔ Automatic dependency resolution  
✔ Integrated batch + streaming support  
✔ Built-in Auto CDC  
✔ Incremental processing engine  
✔ Reduced code complexity  
✔ Better observability  
✔ Scalable and maintainable architecture  

---

## 🛠 Core Technologies Used

| Technology | Role |
|-------------|-------|
| Databricks Free Edition | Platform for notebooks, compute, execution |
| Apache Spark | Distributed data processing engine |
| Delta Lake | ACID-compliant storage layer |
| Lakeflow / SDP | Declarative pipeline framework |
| AWS S3 | Object storage for raw data |
| Unity Catalog | Governance and access management |

---

## 📊 Key Concepts Demonstrated

- Medallion Architecture
- Batch + Streaming unification
- Auto CDC (Change Data Capture)
- Incremental refresh design
- Schema evolution handling
- Data validation using expectations
- Role-based access control
- AI-assisted analytics (Genie)

---

## 🎯 Final Takeaways

- Built a production-style ETL pipeline end-to-end on Databricks Free Edition.
- Leveraged declarative data engineering patterns.
- Structured datasets into Bronze, Silver, and Gold layers.
- Implemented incremental refresh using streaming.
- Applied governance and access control best practices.
- Prepared analytics-ready datasets for BI and AI use cases.
