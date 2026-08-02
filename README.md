# 💳 Credit Card Fraud Analytics — Enterprise Data Warehouse & BI Solution

> An end-to-end SSIS ETL pipeline and dimensional data warehouse built to power executive fraud-risk analytics on **1,296,675** real-world credit card transactions.

**Author:** Youssef · Data Engineering & Analytics · Built during an internship at **GBG — Global Brands Group**

---

## 📌 Overview

Credit card fraud is a compounding financial risk for banks and payment networks. This project takes a raw, unindexed 1.3M-row transactional dataset and transforms it into an authoritative, query-ready analytical model — enabling fraud analysts and executives to instantly answer questions like:

- Which merchants and categories carry the highest fraud exposure?
- How does fraud velocity shift across weekends and late-night hours?
- Which customer demographics are most vulnerable?
- What is the systemic fraud rate across the entire portfolio?

The solution follows a classic **Microsoft BI stack** end to end: raw CSV → SSIS ETL → SQL Server dimensional warehouse → Power BI semantic model → executive dashboard.

---

## 🏗️ Architecture

```
                 ┌──────────────┐
  Flat File CSV  │   ODS Layer  │  Raw landing zone (TRUNCATE + load, error redirection)
  (1.29M rows)  ─▶  Operational │
                 │  Data Store  │
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │  STG Layer   │  Cleansing, TRIM/UPPER standardization,
                 │  (Staging)   │  type casting, null handling, derived columns
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │  DWH Layer   │  Dimensional model (Star Schema)
                 │ (Warehouse)  │  SCD Type 1 & Type 2 on Dim_Customer
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │   Power BI   │  Semantic layer + DAX measures +
                 │    Portal    │  4-page executive dashboard
                 └──────────────┘
```

Every layer is isolated and independently auditable — each SSIS package logs **start / success / failure** status, row counts, and rejected records to a dedicated audit framework, so the entire pipeline is traceable end to end.

---

## 🗃️ Data Source

- **Dataset:** [Kaggle — Credit Card Transactions Dataset](https://www.kaggle.com/datasets/priyamchoksi/credit-card-transactions-dataset) (`priyamchoksi/credit-card-transactions-dataset`)
- **Volume:** 1,296,675 rows × 24 source attributes
- **Format:** Flat-file CSV

| Domain | Example Columns |
|---|---|
| Transaction Core | `trans_date_trans_time`, `cc_num`, `amt`, `trans_num`, `is_fraud` |
| Merchant Profile | `merchant`, `category`, `merch_lat`, `merch_long`, `merch_zipcode` |
| Cardholder Demographics | `first`, `last`, `gender`, `city`, `state`, `city_pop`, `job`, `dob` |

---

## 🧹 Data Cleaning & Conditioning

Exploratory profiling (Python — Pandas, NumPy, Matplotlib in Jupyter) surfaced several data-quality issues that were resolved during ETL:

| Issue | Resolution |
|---|---|
| `trans_date_trans_time` stored as raw string | Parsed and cast to `DATETIME`, with derived Year / Quarter / Month / Day / Hour / Weekend Flag |
| `merch_zipcode` ~16% null (1,100,702 / 1,296,675 non-null) | Spatial recovery via `merch_lat`/`merch_long`; irresolvable rows flagged with a documented fallback token (`-999`) rather than dropped |
| Inconsistent `merchant` / `job` casing & whitespace | Universal `TRIM()` + `UPPER()` normalization |
| Artificial `fraud_` prefix on merchant names | Removed via substring logic |
| Risk of BLOB generation on load | Explicit casting to `NVARCHAR` / `DECIMAL` / `BIT` throughout |

---

## ⭐ Dimensional Model (Star Schema)

Designed in **Oracle SQL Developer Data Modeler**, the warehouse is a single fact table surrounded by five conformed dimensions, connected by deterministic 1:M relationships.

| Table | Role |
|---|---|
| `Fact_Transactions` | Grain: one row per transaction — `amt`, `is_fraud`, FKs to all dimensions |
| `Dim_Customer` | Cardholder demographics — **SCD Type 2** for address/city relocation, **SCD Type 1** for name corrections |
| `Dim_Merchant` | Vendor name + zoning/zip metadata |
| `Dim_Category` | Merchant category classification |
| `Dim_Date` | Conformed calendar (Year, Quarter, Month, Day, Weekend Flag) |
| `Dim_Time` | 24-hour matrix (Hour, Minute, Second, Part of Day) |

```sql
CREATE TABLE Fact_Transactions (
    Transaction_SK INT IDENTITY(1,1) PRIMARY KEY,
    trans_num      VARCHAR(100) NOT NULL,
    Customer_SK    INT NOT NULL FOREIGN KEY REFERENCES Dim_Customer(Customer_SK),
    Merchant_SK    INT NOT NULL FOREIGN KEY REFERENCES Dim_Merchant(Merchant_SK),
    Category_SK    INT NOT NULL FOREIGN KEY REFERENCES Dim_Category(Category_SK),
    Date_SK        INT NOT NULL FOREIGN KEY REFERENCES Dim_Date(Date_SK),
    Time_SK        INT NOT NULL FOREIGN KEY REFERENCES Dim_Time(Time_SK),
    amt            DECIMAL(18,2) NOT NULL,
    is_fraud       BIT NOT NULL
);
```

---

## ⚙️ SSIS ETL Pipeline

This repo contains the SQL Server Integration Services project (`Credit_Card_ETL.dtproj`) implementing the pipeline:

| Package | Responsibility |
|---|---|
| `ods.dtsx` | Loads raw flat-file rows into the ODS landing zone; malformed rows redirected to `Error_Data` via the Redirect Rows pattern instead of halting the run |
| `Stg.dtsx` | Row counting → Upper/TRIM standardization → data-type standardization → rejected-row redirect → merchant/zip handling → date-column derivation → writes to `Stg_des` |
| DWH load packages | Sequence-Container-enforced load order: `Dim_Date → Dim_Time → Dim_Category → Dim_Merchant → Dim_Customer`, **then** `Load_Fact_Transaction` — guaranteeing every FK exists before the fact loads |
| `Dim_Customer` SCD package | Lookup against existing customers → `CUSTOMER_CHANGES` conditional split → routes to **new-row insert**, **Type 1 overwrite**, or **Type 2 expire-and-version** |

**Key techniques used:**
- ✅ Full Cache mode on all Lookup transformations (mitigates latency at 1.2M+ row scale)
- ✅ Fast Load / Table Lock OLE DB Destinations (minimal transaction-log overhead)
- ✅ Explicit Data Conversion (`DT_WSTR → NVARCHAR`) to avoid BLOB payload generation
- ✅ Deterministic audit logging (`SQL – Log Start / Success / Failure`) on every package

---

## 📊 Semantic Layer & DAX Measures

The Power BI semantic model uses a columnar in-memory tabular architecture, with relationships activated strictly through integer surrogate keys (no runtime string matching).

| Measure | Purpose |
|---|---|
| `Total_Transactions` | `COUNTROWS('Fact_Transactions')` |
| `Total_Financial_Volume` | `SUM('Fact_Transactions'[amt])` |
| `Active_Unique_Customers` | `DISTINCTCOUNT('Fact_Transactions'[Customer_SK])` |
| `Fraud_Incident_Cases` | `CALCULATE(COUNTROWS(...), is_fraud = 1)` |
| `Total_Fraud_Losses` | `CALCULATE(SUM([amt]), is_fraud = 1)` |
| `Fraud_Rate_Percent` | `DIVIDE([Fraud_Incident_Cases], [Total_Transactions], 0)` |
| `Average_Fraud_Ticket` | `CALCULATE(AVERAGE([amt]), is_fraud = 1)` |
| `Average_Victim_Age` | `CALCULATE(AVERAGE(Dim_Customer[Age]), is_fraud = 1)` |
| `Urban_Risk_Index` | `CALCULATE(AVERAGE(Dim_Customer[city_pop]), is_fraud = 1)` |

---

## 📈 Executive Power BI Portal

A 5-page interactive report (Welcome, Business Overview, Temporal Fraud Analytics, Customer Demographics, Fraud Intelligence), driven by a synchronized slicer panel (`Month_Name`, `Weekend_Flag`, `Gender`, `Part_Of_Day`).

**Headline findings surfaced by the model:**

| Metric | Value |
|---|---|
| Total transactions processed | 572K (of 1.29M source rows, post-conditioning) |
| Total financial volume | $40.22M |
| Systemic fraud rate | 0.60% |
| Total fraud losses | $1.75M |
| Average transaction value | $70.32 |
| Average fraudulent transaction | $521.30 (**~7.4x** the norm) |
| Average victim age | 55 |
| Highest-risk category | `shopping_net` (1.75% fraud rate, $749K in losses) |
| Highest-risk time window | Night-time, weekend-weighted |

> ⚠️ **Note on the 85.86% "Merchant Fraud Rate" KPI:** this reflects the share of *merchants that have recorded at least one fraudulent transaction ever* (595 of 693) — not a per-transaction fraud rate. The systemic, transaction-level fraud rate is 0.60%.

---

## 🧰 Technology Stack

| Layer | Technology |
|---|---|
| Data Profiling & EDA | Python (Pandas, NumPy, Matplotlib) in Jupyter Notebook |
| Dimensional Modeling | Oracle SQL Developer Data Modeler |
| RDBMS & Storage | Microsoft SQL Server |
| ETL Orchestration | SQL Server Integration Services (SSIS) |
| Visualization | Power BI Desktop & Service |

---

## 📂 Repository Structure

```
Credit_Card_ETL/
├── Credit_Card_ETL.dtproj        # SSIS project file
├── Credit_Card_ETL.database      # Database reference project
├── Credit_Card_ETL.slnx          # Solution file
├── ods.dtsx                      # ODS ingestion package (raw load + error redirection)
├── Stg.dtsx                      # Staging cleansing & standardization package
├── LocalHost.CreditCardDW.conmgr # Connection manager — target data warehouse
├── Source_Data.conmgr            # Connection manager — source flat files
├── Project.params                # SSIS project parameters
└── README.md
```

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Youssef-Aboshosha/Credit_Card_ETL.git
   ```
2. Open `Credit_Card_ETL.slnx` (or `.dtproj`) in **Visual Studio with SSIS/SSDT** installed.
3. Update the connection managers (`LocalHost.CreditCardDW.conmgr`, `Source_Data.conmgr`) to point to your local SQL Server instance and source CSV path.
4. Run the packages in order: `ods.dtsx` → `Stg.dtsx` → dimension load packages → fact load package.
5. Connect Power BI Desktop to the resulting warehouse to explore the semantic model and dashboards.

---

## 🔮 Future Enhancements

- [ ] Migrate from full-load truncate/reload to incremental loading (Change Data Capture) with automated SCD Type 2 versioning
- [ ] Migrate the semantic tier to a cloud-scale platform for elastic scalability
- [ ] Integrate a Python-based ML scoring engine to generate real-time fraud-probability features
- [ ] Extend the demographic risk model with device/channel-level signals (card-present vs. card-not-present)
- [ ] Evaluate Clustered Columnstore Indexes (CCI) to further compress the fact table

---

## 📄 License & Data Attribution

This project uses the [Kaggle Credit Card Transactions Dataset](https://www.kaggle.com/datasets/priyamchoksi/credit-card-transactions-dataset) for educational and portfolio purposes. Please refer to the dataset's own license terms on Kaggle before reuse.

---

*Built by [Youssef](https://github.com/Youssef-Aboshosha) during a Data Engineering & Analytics internship at GBG — Global Brands Group.*
