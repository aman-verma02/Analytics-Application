# Snowflake: Full Architecture, Data Flow & Ecosystem

## 1. Why Organizations Use Snowflake — The Problem It Solves

Before Snowflake, data platforms forced a trade-off:

- **On-prem data warehouses** (Teradata, Oracle Exadata) — fast but rigid, expensive to scale, compute and storage tied together (scale one, you scale both).
- **Hadoop-based data lakes** — cheap storage, flexible, but slow, complex to manage, poor SQL experience, and required heavy engineering just to query data.
- **Early cloud warehouses (Redshift)** — better, but still coupled compute+storage in "clusters" — if 50 analysts query at once, everyone waits in the same queue, and you can't isolate workloads (an ETL job could choke a BI dashboard).

**Snowflake's core innovation**: it fully separates **storage**, **compute**, and **cloud services (brain)** into independent layers that scale independently, on top of commodity cloud object storage (S3 / Azure Blob / GCS). This solves:

| Problem | Snowflake's Answer |
|---|---|
| Compute contention (ETL jobs blocking BI queries) | Spin up separate, isolated "virtual warehouses" per workload |
| Paying for idle compute | Auto-suspend/auto-resume compute per second |
| Scaling storage vs compute together | Independent scaling — storage grows infinitely and cheaply, compute scales on demand |
| Data silos across teams/departments/companies | Secure Data Sharing — share live data without copying it |
| Semi-structured + structured data living in different systems | Native JSON/Avro/Parquet querying alongside relational tables |
| Complex infrastructure management (indexing, vacuuming, partitioning) | Fully managed — no tuning, no DBA-style maintenance |
| Cross-cloud/cross-region data movement | Runs natively on AWS, Azure, and GCP with replication built in |

Organizations adopt Snowflake to consolidate their data warehouse, data lake, and data sharing needs into **one platform**, with near-zero infrastructure management, elastic cost control, and strong governance — used heavily by BI teams, data engineering, data science/ML teams, and increasingly for data monetization (selling/sharing datasets via the Snowflake Marketplace).

---

## 2. The Three-Layer Architecture

```mermaid
flowchart TB
    subgraph CS["🧠 Cloud Services Layer"]
        direction LR
        A1[Authentication & Access Control]
        A2[Query Parsing & Optimization]
        A3[Metadata Management]
        A4[Infrastructure Management]
        A5[Security / Encryption Keys]
    end

    subgraph CC["⚙️ Compute Layer — Virtual Warehouses"]
        direction LR
        B1["Warehouse A\n(ETL - Large)"]
        B2["Warehouse B\n(BI Dashboards - Small)"]
        B3["Warehouse C\n(Data Science - XL)"]
    end

    subgraph ST["🗄️ Storage Layer"]
        direction LR
        C1[(Micro-Partitions\non S3 / Azure Blob / GCS)]
    end

    CS -->|"Optimized query plan"| CC
    CC -->|"Reads/Writes\ncompressed columnar data"| ST
    ST -->|"Metadata stats\n(min/max, nulls)"| CS

    style CS fill:#4a90d9,color:#fff
    style CC fill:#f5a623,color:#fff
    style ST fill:#7ed321,color:#fff
```

**Cloud Services Layer (the "brain")** — Stateless services that handle authentication, access control, query parsing/optimization, transaction management, and metadata (table stats, micro-partition pruning info). This layer decides *how* a query should run, but never touches data itself.

**Compute Layer (Virtual Warehouses)** — Independent clusters of compute (MPP — massively parallel processing) that actually execute queries. Each "warehouse" is isolated: an ETL warehouse loading 500GB won't slow down a BI warehouse running dashboard queries, because they don't share CPU/memory. Warehouses can be resized (XS → 4XL), auto-suspended when idle (saving cost), and auto-resumed on the next query.

**Storage Layer** — All data is stored in compressed, columnar **micro-partitions** (50–500MB uncompressed each) on the cloud provider's object storage. Snowflake automatically handles partitioning, clustering metadata, compression, and encryption — no manual indexing or vacuuming like traditional databases.

---

## 3. End-to-End Data Flow (Ingest → Store → Query)

```mermaid
flowchart LR
    subgraph SRC["Data Sources"]
        S1[App DBs / CDC]
        S2[APIs / SaaS Tools]
        S3[Files: CSV, JSON, Parquet]
        S4[Streaming: Kafka/Kinesis]
    end

    subgraph INGEST["Ingestion"]
        I1["Stage\n(Internal/External)"]
        I2["COPY INTO\n(bulk load)"]
        I3["Snowpipe\n(continuous/auto-ingest)"]
    end

    subgraph TRANSFORM["Transformation (ELT)"]
        T1[Raw Landing Tables]
        T2["Streams + Tasks\n(CDC-style incremental)"]
        T3["dbt / Stored Procs\n(SQL, Python, Java, Scala)"]
        T4[Curated / Modeled Tables]
    end

    subgraph SERVE["Consumption"]
        Q1[BI Tools: Tableau, Power BI]
        Q2[Data Science / ML - Snowpark]
        Q3[Reverse ETL to Apps]
        Q4[Data Sharing / Marketplace]
    end

    S1 --> I1
    S2 --> I1
    S3 --> I1
    S4 --> I3
    I1 --> I2
    I2 --> T1
    I3 --> T1
    T1 --> T2 --> T3 --> T4
    T4 --> Q1
    T4 --> Q2
    T4 --> Q3
    T4 --> Q4
```

**Staging** — Files land in a "stage" first: either an **internal stage** (Snowflake-managed storage) or **external stage** (your own S3/Blob/GCS bucket that Snowflake reads from directly, no data duplication needed).

**Bulk load (`COPY INTO`)** — The standard batch-load command. Snowflake reads staged files in parallel across the active virtual warehouse's compute nodes, automatically handling schema mapping, error tolerance, and file-format parsing (CSV, JSON, Parquet, Avro, ORC, XML).

**Snowpipe** — Continuous, event-driven micro-batch ingestion. A cloud storage event (e.g., new file in S3) triggers automatic loading within seconds — no orchestrator needed. Snowpipe Streaming goes further, ingesting row-by-row from Kafka without staging files at all.

**Streams + Tasks** — Snowflake's native CDC (change data capture) mechanism. A **Stream** tracks inserts/updates/deletes on a table since it was last consumed; a **Task** is a scheduled/triggered SQL or procedural job. Chaining Streams → Tasks builds incremental ELT pipelines entirely inside Snowflake, without external orchestration tools.

**Transformation (ELT, not ETL)** — The dominant pattern in Snowflake is **Extract → Load → Transform**: raw data is loaded first, then transformed *inside* Snowflake using SQL, dbt, stored procedures, or Snowpark (Python/Java/Scala). This differs from legacy ETL where transformation happened *before* loading, on a separate compute engine.

---

## 4. Storage Internals — Micro-Partitions

```mermaid
flowchart TB
    T["Table: orders (500M rows)"] --> MP1["Micro-Partition 1\n~50-500MB compressed\ncolumnar, immutable"]
    T --> MP2["Micro-Partition 2"]
    T --> MP3["Micro-Partition 3"]
    T --> MPN["... Micro-Partition N"]

    MP1 --> META1["Metadata:\nmin/max values, distinct count,\nnull count per column"]
    MP2 --> META2[Metadata]
    MP3 --> META3[Metadata]

    Q["Query: WHERE order_date = '2026-08-01'"] -.->|"Pruning:\nskip partitions outside range"| MP1
    Q -.-> MP3

    style MP1 fill:#7ed321,color:#000
    style MP3 fill:#7ed321,color:#000
    style MP2 fill:#d0021b,color:#fff,stroke-dasharray: 5 5
    style MPN fill:#d0021b,color:#fff,stroke-dasharray: 5 5
```

Every table is automatically cut into **immutable, compressed, columnar micro-partitions**. Each one stores metadata (min/max, nulls, distinct counts) *about itself* at the Cloud Services layer. When a query runs, Snowflake's optimizer uses this metadata to **prune** — skip entire partitions that can't match the filter — without ever scanning that data. This is why Snowflake needs no manual indexes: pruning + columnar compression does most of the work traditional indexing would.

**Time Travel & Fail-safe**: because partitions are immutable, updates/deletes just create new partitions and mark old ones inactive rather than overwriting. This lets Snowflake offer **Time Travel** (query/restore data as it existed up to 90 days ago) and **Fail-safe** (7-day disaster recovery window) essentially for free from an engineering standpoint.

---

## 5. Query Execution Flow

```mermaid
sequenceDiagram
    participant U as User / BI Tool
    participant CS as Cloud Services
    participant VW as Virtual Warehouse
    participant ST as Storage (Micro-Partitions)
    participant Cache as Result Cache

    U->>CS: Submit SQL query
    CS->>Cache: Check result cache (24hr, identical query)
    alt Cache Hit
        Cache-->>U: Return cached result instantly
    else Cache Miss
        CS->>CS: Parse + optimize query plan
        CS->>VW: Dispatch optimized plan
        VW->>ST: Request only pruned partitions
        ST-->>VW: Return relevant columnar data
        VW->>VW: Local disk cache (SSD) + compute
        VW-->>U: Return result set
        VW-->>Cache: Store result for reuse
    end
```

Snowflake checks its **result cache** first — if an identical query was run recently by anyone with access, the result returns instantly with **zero compute cost**. On a cache miss, the Cloud Services layer optimizes the plan, dispatches it to the active warehouse, and that warehouse uses **local SSD caching** (the "warehouse cache") to avoid re-reading the same remote storage repeatedly across queries in a session. This multi-tier caching is a major reason Snowflake feels fast for repetitive BI workloads.

---

## 6. Virtual Warehouses — Compute Isolation & Elasticity

```mermaid
flowchart TB
    subgraph "Same Data (Storage Layer - shared)"
        D[(orders, customers, products tables)]
    end

    WH1["Warehouse: LOAD_WH\nSize: Large\nRuns: nightly ETL"] --> D
    WH2["Warehouse: BI_WH\nSize: Small\nRuns: Tableau dashboards"] --> D
    WH3["Warehouse: DS_WH\nSize: X-Large\nRuns: ML feature engineering"] --> D
    WH4["Warehouse: ADHOC_WH\nSize: Medium\nRuns: Analyst queries"] --> D

    style D fill:#7ed321,color:#000
```

Because storage is shared and decoupled, multiple teams can hit the **same tables simultaneously** through **separate warehouses**, with zero resource contention. Each warehouse:
- Scales up/down in seconds (size = compute power)
- Can **multi-cluster** — auto-add parallel clusters of the same size when concurrent query load spikes (great for BI tools with many simultaneous users)
- **Auto-suspends** after idle minutes and **auto-resumes** on the next query, so you only pay per-second for active compute

This is the direct answer to "why doesn't my nightly load job slow down the CEO's dashboard" — they simply run on different warehouses against the same underlying data.

---

## 7. The Broader Snowflake Environment

```mermaid
flowchart TB
    subgraph Ext["External Ecosystem"]
        E1[Fivetran / Airbyte - EL]
        E2[dbt - Transform]
        E3[Airflow / Prefect - Orchestration]
        E4[Tableau / Looker / Power BI - BI]
        E5[Kafka / Kinesis - Streaming]
    end

    subgraph SF["Snowflake Platform"]
        direction TB
        SF1[Databases / Schemas / Tables]
        SF2[Snowpark - Python/Java/Scala compute]
        SF3[Snowsight - Native Web UI]
        SF4[Snowpipe / Streams / Tasks]
        SF5[Secure Data Sharing]
        SF6[Snowflake Marketplace]
        SF7[Cortex - Native GenAI/LLM functions]
        SF8[Time Travel / Zero-Copy Cloning]
    end

    subgraph Cloud["Underlying Cloud"]
        C1[AWS S3 / Azure Blob / GCS]
    end

    E1 --> SF4
    E5 --> SF4
    SF1 --> E2
    E2 --> SF1
    E3 -.orchestrates.-> E1
    E3 -.orchestrates.-> E2
    SF1 --> E4
    SF1 <-.-> SF5
    SF5 <-.-> SF6
    SF1 --> C1
```

Snowflake rarely sits alone — it's the **hub of a modern data stack**:
- **EL tools** (Fivetran, Airbyte, Stitch) pull data from SaaS apps/DBs into Snowflake.
- **dbt** handles transformation logic as version-controlled SQL, executed *by* Snowflake compute.
- **Orchestrators** (Airflow, Dagster) schedule the pipeline end-to-end, though Snowflake's own Tasks can replace simple cases.
- **Snowsight** is Snowflake's native web UI for writing SQL, building dashboards, and monitoring warehouses/costs.
- **Snowpark** lets data scientists/engineers write Python, Java, or Scala that executes *inside* Snowflake's compute (data never leaves the platform — important for governance).
- **Cortex** adds native LLM/GenAI functions (summarization, sentiment, translation, and a full RAG/agent framework) directly callable via SQL.
- **Zero-Copy Cloning** lets you instantly "clone" a multi-TB database for dev/test — it only stores metadata pointers, not a physical copy, until data diverges.

---

## 8. Data Sharing — Snowflake's Signature Feature

```mermaid
flowchart LR
    subgraph Provider["Data Provider Account"]
        P1[(Live Table)]
        P2[Share Object]
    end

    subgraph Consumer1["Consumer Account A"]
        C1[Read-only Access\nvia Share]
    end

    subgraph Consumer2["Consumer Account B"]
        C2[Read-only Access\nvia Share]
    end

    subgraph MKT["Snowflake Marketplace"]
        M1[Public/Paid Datasets]
    end

    P1 --> P2
    P2 -->|"No data copied\nno FTP/API needed"| C1
    P2 --> C2
    P1 -.publish.-> M1
    M1 -.subscribe.-> Consumer1
```

Unlike traditional data exchange (exporting files, APIs, FTP), Snowflake's **Secure Data Sharing** grants read-only access to *live* data in place — the consumer queries it directly against the provider's storage, with **zero data movement or duplication**. This underpins the **Snowflake Marketplace**, where companies publish datasets (financial, weather, demographic, etc.) that other accounts can subscribe to instantly. It's a major reason large enterprises and data-vendor companies standardize on Snowflake — it turns data into a distributable product.

---

## 9. Summary — Why It All Fits Together

| Layer/Feature | What It Gives You |
|---|---|
| Decoupled storage/compute/services | Scale each independently, no contention between workloads |
| Micro-partitions + automatic pruning | No manual indexing/tuning, fast filtered queries |
| Multi-tier caching (result + warehouse) | Repeated BI queries often cost near-zero compute |
| Snowpipe / Streams / Tasks | Near real-time ingestion + incremental ELT natively |
| Time Travel / Fail-safe / Zero-Copy Clone | Cheap recovery, cheap dev/test environments |
| Secure Data Sharing / Marketplace | Distribute or monetize data without copying it |
| Snowpark / Cortex | Run ML/Python and even GenAI without moving data out |
| Per-second billing, auto-suspend | Pay only for compute actually used |

This combination — elastic, isolated compute over infinitely scalable shared storage, wrapped in a fully managed, SQL-first, zero-tuning platform — is why organizations move both their data warehouse *and* increasingly their data lake and data-sharing workloads onto Snowflake rather than stitching together separate systems for each.