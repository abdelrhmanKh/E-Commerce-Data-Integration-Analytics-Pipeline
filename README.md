# E-Commerce Data Integration & Analytics Pipeline

**Digital Egypt Pioneers Initiative (DEPI) · Data Engineer**

How can analysts compare sales across days, channels and product groups when the source has no order IDs? This project combines three H&M CSV files in Azure, isolates invalid records and preserves repeated purchases when it groups sales for reporting.

[![Roadmap from H&M files through Azure storage, Spark validation and the SQL warehouse to two reporting views](docs/retail-roadmap.png)](docs/retail-roadmap.png)

[Open the full-resolution roadmap](docs/retail-roadmap.png) · [Download the one-page PDF](docs/retail-roadmap.pdf)

## How the data moves

| Stage | What happens | Output |
| --- | --- | --- |
| Ingest | Copy articles, customers and transactions into Azure Data Lake Storage Gen2. Check file sizes and sample hashes. | Bronze files and a batch manifest |
| Validate | Run Apache Spark notebooks in Azure Synapse. Check dates, prices and customer and article keys. | Silver Parquet files, rejected lines and a quality report |
| Model | Group valid lines by date, customer, article, channel and exact price. Store the number of lines in each group. | Gold sales groups |
| Load | Reconcile staging totals before committing the snapshot to Azure SQL Database. Update customer and article attributes in place (SCD Type 1). | `dw.fact_sales` and four dimensions for customer, article, date and channel |
| Report | Compare both views with the accepted source lines and total price. | Daily sales by channel and monthly sales by product group and channel |

## Batch B001 results

The team ran the notebooks interactively in Azure Synapse on **14 December 2026**. The transaction data covers **20 September 2018 to 22 September 2020**.

| Source | Input rows | Accepted | Quarantined |
| --- | ---: | ---: | ---: |
| Articles | 105,542 | 105,542 | 0 |
| Customers | 1,371,980 | 1,371,980 | 0 |
| Transaction lines | 31,797,873 | 31,743,818 | 54,055 |

The quality checks isolated 31,751 lines with missing prices, 15,881 with zero or negative prices and 6,423 with invalid dates. Every accepted line matched a customer and an article.

**Why the warehouse has fewer rows.** The 31,743,818 accepted lines form 28,768,768 sales groups. Two identical lines could represent separate purchases. Counting each group once would undercount purchases by 2,975,050 lines. The warehouse retains their frequency in `line_count`.

## Reading the sales data

Use `dw.v_sales_daily` for daily comparisons across channels and `dw.v_sales_by_product_group` for monthly comparisons across product groups. Both views matched the accepted line count and total price. This read-only query checks the same measures directly in the warehouse.

```sql
SELECT
    COUNT_BIG(*) AS sales_groups,
    SUM(CAST(line_count AS bigint)) AS purchase_lines,
    SUM(price * line_count) AS total_price
FROM dw.fact_sales;
```

Prices remain in source units. The files do not establish a currency or identify distinct orders.

## Verification and next steps

A test with mismatched counts stopped before the warehouse update. Replaying the approved snapshot left the totals unchanged and kept a single audit entry. A separate test confirmed that a customer update retained the original key.

The next step is to validate the automated `pl_retail_snapshot` pipeline in Synapse Studio with a new batch and confirm its runtime permissions. Power BI can then use the two reporting views. B001 verifies the interactive load and SQL reports only.

## Project documentation

- [Source files and Bronze ingestion](ingestion/README.md)
- [Original project plan and requirements](docs/E-Commerce_Data_Pipeline_Project_Documentation_Parts_1-3.pdf) – The October proposal describes an earlier Airflow design. The Azure workflow above reflects the December B001 run.
