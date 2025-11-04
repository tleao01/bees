### Objective

Develop an automated data pipeline that extracts brewery information from the Open Brewery DB API, processes it following a Medallion Architecture (Bronze, Silver, Gold), and delivers an aggregated analytical view of breweries by type and location.



### Solution

It's been decided to design a simple solution for this objective as we are not talking about a complex problem. A simple and efficient solution is better to handle all maintenance work and also way cheaper than a complex one where the Team would need more hours and resources to accomplish it.

This solution was implemented on the Free version of Databricks platform where we can make a good use of jobs and pipelines to orchestrate our codes. So all the events of our process would be integrated in only one tool making it easier to maintain and develop.

In case of reproducing the environment, follow these steps:

- Clone the github repository into a Databricks account.
- Validate if there is a Bronze, Silver and Gold folder in the home of the repository.
- Create a job in the Jobs & Pipelines menu. In the job, go to its settings and click Edit as YAML option.
- Paste the content of the file.

The job should rund and execute all three notebooks and create 3 delta tables.



### Architecture

- API: Data source.
- Databricks Jobs: Orchestrator that gathers data and starts an ELT process. It also handles failures, retries and notifications.
- Databricks Notebooks: One folder per Medallion Architecure layer. In each folder there is one notebook per object (table). There is also a folder containing the json file for the job creation inside Databricks.
- Medallion Architecture: Data design pattern to handle ELT processes.

This approach is highly scalable, and the medallion architecture ensures data integrity, performance, and ease of use across different processing stages.


### Overview of the Code Logic

This code implements a process for handling and transforming brewery data from the **Open Brewery DB API** into a structured and optimized data pipeline using the **Medallion Architecture** in **Databricks**. It involves three key stages: **Bronze**, **Silver**, and **Gold**.

---

### **1. Bronze Layer** – Raw Data Ingestion and Upsert

* **Data Ingestion**:
  The code starts by fetching data from the **Open Brewery DB API** using the `requests` library. The data, which is returned in JSON format, is then parsed and stored in a variable `json_data`.

* **Table Creation**:
  A new table called `open_breweries` is created in the **bronze** schema (if it doesn't already exist) to store the raw brewery data. The table is created using **Delta** format, which is ideal for efficient processing, versioning, and time travel.

* **Schema Definition**:
  A `StructType` schema is defined to match the structure of the JSON data. The schema specifies the types of each field, including `STRING`, `FLOAT`, and `LONG`.

* **Dataframe Creation**:
  A **Spark DataFrame** is created from the JSON data and the schema. This DataFrame represents the raw data in a structured format.

* **Upsert (Merge)**:
  The code performs an **upsert** (a combination of update and insert) operation using a **Delta Merge**. This operation ensures that the `open_breweries` table in the **bronze** layer is updated with the latest data from the DataFrame:

  * If the record with the same `id` exists, it updates the record.
  * If the record doesn't exist, it inserts a new record.

---

### **2. Silver Layer** – Data Cleansing and Transformation

* **Table Creation**:
  In the **silver** schema, a new table called `breweries` is created. The table is partitioned by the `state_province` column, which helps optimize data storage and query performance based on geographic regions.

* **Data Cleansing**:
  Data from the **bronze** table is retrieved, and **leading/trailing whitespace** is removed from all **string-type columns** using the `trim()` function. This ensures that the data is clean and ready for downstream use.

* **Upsert (Merge)**:
  The cleansed data is then **merged** into the **silver** table. As with the bronze layer, if the `id` of a record already exists in the table, it is updated; otherwise, a new record is inserted.

---

### **3. Gold Layer** – Aggregation and Business-Ready View

* **Aggregation Query**:
  In the **gold** layer, an **aggregation query** is executed on the `silver.breweries` table to calculate the number of breweries (`Quantity`) per `state_province` and `brewery_type`. This is a simple **group-by** operation, which provides valuable insights into the number of breweries by state and type.

* **Materialized View**:
  The aggregation results are stored as a **materialized view** called `view_agg_breweries_qty`. Materialized views are useful because they store the results of a query for faster access, rather than re-running the query every time. This view is created using the `CREATE OR REPLACE VIEW` SQL statement, which ensures that the view is always up-to-date with the latest data.

---

### **Summary of Key Stages and Operations**

1. **Bronze Layer**:

   * Ingest raw data from the Open Brewery DB API.
   * Create a Delta table for storing the raw data.
   * Perform an upsert operation to update the data table with new records or changes.

2. **Silver Layer**:

   * Clean and standardize data by trimming whitespace from string fields.
   * Create a partitioned Delta table for optimized querying.
   * Merge the cleansed data into the **silver** table.

3. **Gold Layer**:

   * Perform aggregation on the data (e.g., count breweries by `state_province` and `brewery_type`).
   * Store the aggregation as a materialized view for business intelligence purposes.

---

### **Usage and Benefits**

* **Bronze Layer** provides a staging area where raw data is collected. This ensures the ability to preserve the original dataset for audits or troubleshooting.

* **Silver Layer** ensures that the data is cleaned, standardized, and ready for further processing or reporting. Partitioning helps with performance optimization when querying the data.

* **Gold Layer** aggregates and curates the data, providing business-friendly views that can be consumed by analytics tools or reporting dashboards.

This approach follows the **Medallion Architecture**, ensuring that data is progressively refined from raw to business-ready, while maintaining the ability to trace changes through each layer.

---

### Key Concepts:

* **Delta Lake**: A transactional storage layer that provides ACID guarantees, versioning, and efficient querying for big data.
* **Partitioning**: Dividing the data into smaller, manageable parts based on a column (like `state_province`) to improve query performance.
* **Upsert**: The process of merging new or updated data into an existing dataset, ensuring no duplicates.
* **Materialized View**: A precomputed view that stores the results of a query, optimizing read performance.



### Orchestration

There is a job created that runs the Bronze notebook, then the Silver and for the last the Gold one. In Databricks it is possible to set a threshold warning whenever the execution reaches this duration and also specific errors for timeouts. Also possible to handle job notifications via E-mail or messaging app (Slack, Teams, etc..).



### Improvements

Surely we are talking here about a simple and fast solution for a scenario with 3 tables. However, as a company start growing there is very important segment the department needs to worry about which is Data Governance. 
Nowadays we even have tools that can help the enterprise to keep track os the data, metrics and business rules, not always Data Governance specific but very helpful for the company to distribute data through the company with a very cheap price.

Another thing is Data Quality which is a correlated with Data Governance but requiring more technical approaches like the use of python libraries to handle a specific information in the database.

