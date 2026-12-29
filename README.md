# Retail Sales Data Engineering Pipeline

An end-to-end retail sales data engineering project built with **Azure Data Factory**, **Azure Data Lake Storage Gen2**, and **Power BI**. The project ingests retail sales data, processes it through a Bronze–Silver–Gold architecture, produces analytical summary datasets, and presents the results in a Power BI report and executive dashboard.

> **Project status:** The three ADF child pipelines and parent orchestration pipeline have been created and successfully executed. The Power BI semantic model refresh has also completed successfully. The repository currently contains the source CSV and this documentation; Azure pipeline definitions and Power BI assets are maintained in their respective services unless exported separately.

## Business objective

Create a repeatable data pipeline that turns retail transaction records into clean, validated, analytics-ready datasets and provides business users with a sales overview.

The Power BI report answers questions such as:

- What is the total sales revenue?
- How many orders were processed?
- How does revenue change month by month?
- Which products contribute the most revenue?
- Which categories generate the most revenue?
- Which cities have the highest revenue?

## Architecture

```mermaid
flowchart TD
    A[Retail sales source / REST API] --> B[Azure Data Factory: API-to-Bronze]
    B --> C[ADLS Gen2: Bronze]
    C --> D[Azure Data Factory: Bronze-to-Silver]
    D --> E[ADLS Gen2: Silver - cleaned and validated]
    D --> Q[Quarantine: invalid records]
    E --> F[Azure Data Factory: Silver-to-Gold]
    F --> G1[Gold: Monthly sales]
    F --> G2[Gold: Product sales]
    F --> G3[Gold: Category sales]
    F --> G4[Gold: City sales]
    G1 --> P[Power BI semantic model]
    G2 --> P
    G3 --> P
    G4 --> P
    P --> R[Retail Sales Analytics report]
    R --> DB[Retail Sales Executive Dashboard]

    M[PL_MASTER_RETAIL_SALES] -. orchestrates .-> B
    M -. orchestrates .-> D
    M -. orchestrates .-> F
```

## Technology stack

- **Azure Data Factory (ADF):** REST/API ingestion, Copy Activity, Mapping Data Flows, Execute Pipeline orchestration, and pipeline monitoring.
- **Azure Data Lake Storage Gen2 (ADLS Gen2):** Bronze, Silver, Quarantine, and Gold storage locations.
- **Parquet:** Columnar file format used for processed and analytical outputs.
- **Power BI:** Imported semantic model, report visualizations, and executive dashboard.
- **GitHub:** Source data and project documentation.

## Data source

The repository includes [`retail_sales.csv`](./retail_sales.csv), a sample retail transaction dataset. Its columns include:

`order_id`, `order_date`, `customer_id`, `customer_name`, `product_id`, `product_name`, `category`, `quantity`, `unit_price_inr`, `discount_pct`, `city`, `payment_method`, and `order_status`.

The ADF ingestion pipeline was configured with a REST/API source and an ADLS Gen2 destination. Keep endpoint URLs, credentials, tokens, and other environment-specific values in secure linked-service configuration; do not commit secrets to this repository.

## Data lake layers

| Layer | Purpose | Output |
|---|---|---|
| **Bronze** | Land the source/API response with minimal transformation. | Raw sales data in the dedicated Bronze location. |
| **Silver** | Clean, standardize, and validate the source records. Separate invalid records for review. | Cleaned/validated data and a Quarantine output for invalid records. |
| **Gold** | Aggregate validated records for business analysis. | Four Parquet summary datasets: monthly, product, category, and city sales. |

The project uses a full-snapshot/full-refresh approach for the current source because the configured API is understood to return the same complete set of records on each run. Bronze cleanup and the Silver/Gold sink-clearing settings are intended to prevent old snapshots from accumulating. Confirm the exact destination paths and sink settings in ADF before changing or rerunning the pipeline.

## Azure Data Factory pipelines

The project contains three processing pipelines and one parent pipeline:

| Pipeline | Responsibility |
|---|---|
| `Datamigration` | Copy the source/API response into the Bronze sales location. |
| `PL_Bronze_to_Silver` | Transform, clean, and validate Bronze data; route invalid records to Quarantine. |
| `PL_Silver_Gold` | Produce the four Gold analytical summaries. |
| `PL_MASTER_RETAIL_SALES` | Orchestrate the three child pipelines in sequence using Execute Pipeline activities and **On Success** dependencies. |

Parent execution order:

1. `Datamigration` — API/source to Bronze.
2. `PL_Bronze_to_Silver` — Bronze to Silver and Quarantine.
3. `PL_Silver_Gold` — Silver to Gold.

The parent pipeline was executed successfully during project validation. A successful parent run should still be checked in ADF Monitor at the child-activity level, and output folders should be verified after each run.

## Gold analytical datasets

The Gold layer contains four separate summary datasets:

| Dataset | Analytical purpose | Example report visual |
|---|---|---|
| Monthly sales | Revenue and order metrics by month. | Monthly Revenue Trend line chart. |
| Product sales | Revenue and quantity by product. | Top Performing Products bar chart. |
| Category sales | Revenue and orders by category. | Category-wise Revenue donut chart. |
| City sales | Revenue and orders by city. | City-wise Revenue bar chart. |

The actual column names are defined by the generated Gold files and loaded Power BI queries. Check the schema in the current ADF Data Flow and Power BI semantic model if adapting the project.

## Power BI report and dashboard

The Power BI semantic model imports the four Gold datasets from ADLS Gen2. The report contains six visuals:

1. **Total Revenue** — KPI card using the monthly summary's revenue measure.
2. **Total Orders** — KPI card using monthly order counts.
3. **Monthly Revenue Trend** — line chart by sales month.
4. **Top Performing Products** — bar chart by product revenue.
5. **Category-wise Revenue** — donut chart with category as the legend and the sum of revenue as values.
6. **City-wise Revenue** — bar chart by city revenue.

A separate Power BI dashboard named **Retail Sales Executive Dashboard** was created by pinning the report page as a live tile. The semantic model's refresh history showed a successful refresh after the ADF pipeline run.

> **Refresh note:** ADF pipeline execution and Power BI semantic model refresh are separate operations. The model was refreshed successfully as a separate step; an automatic ADF-to-Power-BI refresh trigger has not been documented as implemented.

## Project screenshots

The following screenshots are included in the `docs/` folder.

### ADF master pipeline

![ADF master pipeline orchestration](docs/master-pipeline.jpg)

### Silver layer data flow

![Silver layer data flow](docs/silver-layer-data-flow.jpg)

### Gold layer data flow

![Gold layer data flow](docs/gold-layer-data-flow.jpg)

### Successful pipeline execution

![ADF pipeline run status](docs/pipeline-run-status.jpg)

### Power BI sales dashboard

![Power BI Retail Sales Executive Dashboard](docs/powerbi-dashboard.jpg)

## Repository structure

```text
Retail-Pipeline/
├── README.md
├── retail_sales.csv
└── docs/
    ├── gold-layer-data-flow.jpg
    ├── master-pipeline.jpg
    ├── pipeline-run-status.jpg
    ├── powerbi-dashboard.jpg
    └── silver-layer-data-flow.jpg
```

The images above are project evidence captured from the ADF and Power BI implementation. ADF pipeline definitions and Power BI model/report files have not been exported into this repository.

Do not add secrets, credentials, SAS tokens, connection strings containing keys, or private tenant details.

## Re-running the project safely

The current source is treated as a complete snapshot. Before triggering the parent pipeline again:

1. Confirm the API/source response and its repeat-run behaviour.
2. Verify that the Bronze Delete Activity targets only the dedicated Bronze sales output folder.
3. Verify that Silver and each of the four Gold sinks clear only their own dedicated output folders, if full refresh is intended.
4. Preserve a backup of the current outputs before the first destructive full-refresh run.
5. Publish the updated child pipelines and parent pipeline.
6. Run the parent pipeline once and inspect all child activities in ADF Monitor.
7. Verify the four Gold output folders and row counts.
8. Refresh the Power BI semantic model separately and check its refresh history.

A cleanup step followed by a failed copy/transformation can leave a destination empty. For a production implementation, consider staging outputs and promoting them only after successful processing, plus retry/error handling and run-level logging.

## Setup and configuration notes

To reproduce the project in another Azure environment, configure:

1. An Azure Data Factory instance and an ADLS Gen2 storage account with the required containers/folders.
2. A secure REST/API linked service and source dataset/activity settings appropriate to the API.
3. An ADLS Gen2 linked service and datasets for Bronze, Silver, Quarantine, and Gold paths.
4. The three child pipelines and the parent Execute Pipeline orchestration.
5. The Power BI ADLS Gen2 connection and semantic model with suitable permissions.

Names and paths in this README describe this project's logical layout. Update them if you export the pipelines or reproduce the solution with different resource names. Never put client secrets, access keys, SAS tokens, passwords, or private endpoint values in source control.

## Future improvements

- Implement true incremental ingestion only if the source API supports a reliable watermark, modified timestamp, or unique change identifier.
- Add pagination and retry handling if required by the API response.
- Add structured logging, failure notifications, and monitoring.
- Use staging folders and a controlled publish step to protect the last successful Gold outputs from failed refreshes.
- Automate Power BI semantic model refresh after successful Gold completion, where licensing and supported APIs permit.
- Export and version-control ADF pipeline definitions and add screenshots of the actual deployed resources.

## Author

**Deepak Rana**  
GitHub: [@DeepakRana07](https://github.com/DeepakRana07)

## Repository

[DeepakRana07/Retail-Pipeline](https://github.com/DeepakRana07/Retail-Pipeline)
