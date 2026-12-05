# Hands-On Lab: Cloud Spanner and Cloud Bigtable with Docker, GCP, and PowerShell

A beginner-friendly, end-to-end lab guide aligned with the 3-hour demonstration session. **Every single command, flag, and line of code is explained** (what it is, what each piece does, why we run it, and what output you should see). All commands in Parts A, B, and C have been tested on Windows PowerShell with Docker Desktop and live Google Cloud.

- **Total time:** ~3 hours (matches the session timetable)
- **Operating system:** Windows 10/11 with PowerShell
- **Cost:**
  - **Parts A & B (Docker emulators):** **$0 / Free** (runs locally on your laptop).
  - **Part C (Real Google Cloud):** **Costs money** while Spanner or Bigtable instances exist (billed hourly, even when idle). Always run the **Cleanup** steps in **Section 8** immediately when finished.

---

## Table of Contents

1. [What You Will Build & Session Agenda](#1-what-you-will-build--session-agenda)
2. [Concepts for Beginners (Spanner vs. Bigtable)](#2-concepts-for-beginners-spanner-vs-bigtable)
3. [Practical Use Cases & Where People Go Wrong](#3-practical-use-cases--where-people-go-wrong)
4. [Install the Tools](#4-install-the-tools)
5. [Part A: Cloud Spanner with Docker Emulator (SQL)](#5-part-a-cloud-spanner-with-docker-emulator-sql)
6. [Part B: Cloud Bigtable with Docker Emulator (NoSQL)](#6-part-b-cloud-bigtable-with-docker-emulator-nosql)
7. [Part C: Run Everything on Real Google Cloud + Dockerized Python App](#7-part-c-run-everything-on-real-google-cloud--dockerized-python-app)
8. [Cleanup (Docker & Real Google Cloud)](#8-cleanup-docker--real-google-cloud)
9. [Troubleshooting](#9-troubleshooting)
10. [Cheat Sheet & Practice Exercises with LLM Prompts](#10-cheat-sheet--practice-exercises-with-llm-prompts)

---

## 1. What You Will Build & Session Agenda

```text
 Your Windows Laptop (PowerShell)
 +-------------------------------------------------------------------+
 |  Parts A & B (Free Local Docker Emulators)                        |
 |    gcloud  ------------->  Container: spanner-emulator            |
 |    (SQL commands)          ports 9010 (gRPC) / 9020 (REST)        |
 |                                                                   |
 |    cbt     ------------->  Container: bigtable-emulator           |
 |    (NoSQL commands)        port 8086                              |
 +-------------------------------------------------------------------+
                 |
                 v  Part C: Same commands + Dockerized Python app
 +-------------------------------------------------------------------+
 |  Real Google Cloud (Project authenticated via gcp-credentials.json)|
 |    Spanner instance: demo-instance (100 PU, regional-asia-south1) |
 |    Bigtable instance: demo-bt (1 node, asia-south1-a)             |
 |    Docker container: lab-app (Python 3.12 reading both services)  |
 +-------------------------------------------------------------------+
```

| Part | Service | Dataset | Core Question Answered |
|---|---|---|---|
| **A** | Cloud Spanner | `Customers` (5 rows) & `Orders` (12 rows) | *"Which customer generated the most revenue each month?"* (SQL) |
| **B** | Cloud Bigtable | `events` clickstream table (36 rows) | *"What did `user001` spend between 10:10 and 10:40?"* (Row-key range scan) |
| **C** | Spanner + Bigtable + Docker | Live GCP instances + `lab-app` container | *"How does a containerized app connect to both databases securely?"* |

### Session Timetable Mapping

| Session Section | Duration | Guide Section |
|---|---|---|
| Section 1: Introduction | 10 min | Sections 1, 2, and 3 |
| Section 2: Cloud Spanner Demo | 70 min | Section 5 (Part A) |
| Mandatory Break | 15 min | Between Part A and Part B |
| Section 3: Cloud Bigtable Demo | 70 min | Section 6 (Part B) |
| Section 4: Conclusion | 15 min | Sections 3 and 10 |
| Self-Study / Live Cloud Lab | Optional | Section 7 (Part C) + Section 8 (Cleanup) |

---

## 2. Concepts for Beginners (Spanner vs. Bigtable)

Read these plain-English definitions before running commands:

| Term | Plain-English Meaning | Example in This Lab |
|---|---|---|
| **PowerShell** | The Windows command-line shell where you type commands. | `mkdir`, `$env:...`, `Select-String` |
| **Docker** | Runs software inside isolated boxes ("containers") so you do not install databases directly on Windows. | `docker run ...` |
| **Image** | A read-only blueprint/package for software (like an installer). | `gcr.io/cloud-spanner-emulator/emulator` |
| **Container** | A running instance of an image (like an opened app). | `spanner-emulator` |
| **Port** | A numbered network doorway on your laptop. Mapping `-p 9020:9020` connects laptop port `9020` to container port `9020`. | `9010`, `9020`, `8086` |
| **Emulator** | A free, local simulator of a Google Cloud database. Same CLI commands, `$0` cost, resets when stopped. | Parts A and B |
| **`gcloud`** | Google Cloud's main CLI tool (manages projects, IAM, Spanner, Bigtable instances). | `gcloud spanner ...` |
| **`cbt`** | A fast, dedicated command-line tool built specifically for Cloud Bigtable data & table operations. | `cbt read events ...` |
| **Project** | The top-level Google Cloud container that holds your APIs, databases, permissions, and billing. | `upgradlabs-...` |
| **Cloud Spanner** | A globally distributed **relational (SQL)** database with ACID transactions and strong consistency. Think *"MySQL/PostgreSQL that scales globally without sacrificing transactions."* | `Customers`, `Orders` |
| **Cloud Bigtable** | A petabyte-scale **wide-column NoSQL** database built for massive write throughput and sub-10ms reads **by row key**. | `events` clickstream |
| **Row Key** | The **only** indexed field in Bigtable. Every row is stored sorted alphabetically by row key. | `user001#20240115100500` |
| **Column Family** | A named group of related columns in Bigtable that share storage/cleanup settings. Declared when creating the table; columns inside it are added dynamically. | `cf` (`cf:action`, `cf:amount`) |
| **DDL / DML** | **DDL** defines table structure (`CREATE TABLE`); **DML** changes rows (`INSERT`, `UPDATE`, `DELETE`). | `schema.sql`, `INSERT INTO ...` |

### How Thinking Changes: SQL vs. NoSQL

- **Cloud Spanner (SQL — Ask what you want):** You normalize data into related tables (`Customers`, `Orders`), enforce integrity with `FOREIGN KEY`, and ask arbitrary questions (`JOIN`, `GROUP BY`, `SUM`, `WHERE`) without redesigning your tables.
- **Cloud Bigtable (NoSQL — Design around your question):** There are **no JOINs, no `GROUP BY`, no server-side `SUM`**. Bigtable only finds rows fast by **exact row key** or **row-key prefix/range**. Your client code (or downstream BigQuery/Dataflow) performs aggregations after reading the matching rows.

> **Decision Rule:** *If your question sounds like SQL, use **Spanner**. If your question sounds like logs, sensor streams, or user timelines, use **Bigtable**.*

---

## 3. Practical Use Cases & Where People Go Wrong

### What Kind of Data Goes Where?

| Database | Best-Fit Data Types | Practical Real-World Use Cases |
|---|---|---|
| **Cloud Spanner** | Financial ledgers, user accounts, orders, inventory, bookings, multi-region metadata | Banking/payment transactions, global e-commerce checkout + live operational dashboards, airline seat inventory, gaming player economies |
| **Cloud Bigtable** | Clickstreams, IoT sensor readings, server/app logs, time-series metrics, ML feature vectors | Real-time fraud feature lookup (`userId` history in <10ms), ad-tech user profiles, smartwatch/vehicle telemetry, financial tick history |
| **BigQuery** *(companion)* | Historical petabyte analytics across billions of rows | End-of-month BI reports, cohort analysis, joining archived Bigtable streams with CRM tables |

### Verified Real-World Customer Case Studies (Further Reading)

- **ShareChat (& Moj) — Spanner + Bigtable:** Migrated 120+ tables & 17 secondary indexes to **Spanner** (~30% cost savings, zero-downtime scaling during a 500% Moj launch spike) while using **Bigtable** for single-index high-throughput storage ([Google Cloud Case Study](https://cloud.google.com/customers/sharechat) | [Migration Blog](https://cloud.google.com/blog/products/databases/social-media-sharechat-migrated-legacy-databases-and-more-to-cloud) | [Spanner Blog](https://cloud.google.com/blog/products/databases/using-spanner-for-non-relational-workloads)).
- **MakeMyTrip — Spanner:** Consolidated 4 fragmented databases into multi-model Spanner ([Multi-Model Spanner Blog](https://cloud.google.com/blog/products/databases/the-power-of-multi-model-spanner-for-the-agentic-era)).
- **Current — Spanner:** Digital banking core achieving 10x lower RTO/RPO ([Current Blog](https://cloud.google.com/blog/products/databases/current-challenger-bank-database-resilience-spanner)).
- **YouTube — Bigtable:** Powers video/channel metadata, view counts, and Change Streams ([YouTube Blog](https://cloud.google.com/blog/products/databases/youtube-runs-on-bigtable)).
- **Wunderkind, Kaiko & Schibsted — Bigtable:** Wunderkind scales to 200k events/sec ([Wunderkind Blog](https://cloud.google.com/blog/products/databases/bigtable-helps-wunderkind-scale-retail-and-media-customers)); Kaiko serves 50M daily crypto transactions in <150ms ([Kaiko Case Study](https://cloud.google.com/customers/kaiko)); Schibsted cut infrastructure costs by 70% ([Schibsted Case Study](https://cloud.google.com/customers/schibsted)).

*(For full distributed architecture ASCII diagrams and the 7-module study plan, see [Spanner_Bigtable_Concepts_Architecture_Plan.md](file:///E:/work/Spanner-and-Bigtable-Demonstration/Spanner_Bigtable_Concepts_Architecture_Plan.md).)*

### Where Beginners & Teams Commonly Go Wrong

1. **Sequential (Monotonic) Primary Keys in Spanner (`1, 2, 3...`):**
   - *Why it fails in production:* Spanner splits data across servers by primary key range. Always-increasing IDs (`1, 2, 3...`) or timestamp-first keys force **every new write onto the single last server** (a **write hotspot**).
   - *Fix:* Use UUIDv4 (`GENERATE_UUID()`), bit-reversed sequences, or composite keys (`TenantId, OrderId`). *(We use `1, 2, 3...` in this lab strictly so the sample output is easy to read.)*
2. **Backwards Row Key in Bigtable (`<timestamp>#<userId>` instead of `<userId>#<timestamp>`):**
   - *Why it fails:* Putting timestamp first sends all current writes to the exact same node (hotspotting) and scatters one user's events across the entire table—forcing a slow full-table scan for *"show me `user001`'s last hour"*.
   - *Fix:* Put the high-cardinality entity (`userId`) first, or prefix with a shard/bucket when needed, and use fixed-width timestamps (`yyyyMMddHHmmss`) so lexicographical sort equals time order.
3. **Expecting SQL Aggregations Inside Bigtable:**
   - *Why it fails:* Trying to run `COUNT(*) WHERE action='purchase'` or `JOIN` in Bigtable doesn't exist in standard `cbt` key-value operations.
   - *Fix:* Fetch the narrow key range and selected columns (`columns=cf:amount`), then aggregate in your application code—or export/federate to BigQuery for heavy BI queries.
4. **Inserting Child Rows Before Parent Rows in Spanner:**
   - *Why it fails:* `Orders` has a `FOREIGN KEY` referencing `Customers(CustomerId)`. Inserting `Orders` first fails with a constraint violation.
   - *Fix:* Always insert `Customers` before `Orders`.
5. **Forgetting Which Target You Are Talking To (Emulator vs. Real GCP):**
   - *Why it fails:* Leaving `$env:BIGTABLE_EMULATOR_HOST` set makes `cbt` talk to Docker even when you meant to test real GCP—or forgetting `gcloud config configurations activate emulator` accidentally sends Spanner commands to your billed GCP project!
   - *Fix:* Always check `gcloud config configurations list` and `echo $env:BIGTABLE_EMULATOR_HOST` before running commands.
6. **Leaving Real Cloud Instances Running After Practice:**
   - *Why it fails:* Spanner processing units and Bigtable nodes bill **every hour**, even with zero queries running.
   - *Fix:* Always run **Section 8 (Cleanup)** and verify both `gcloud spanner instances list` and `gcloud bigtable instances list` print `Listed 0 items`.

---

## 4. Install the Tools

Open **PowerShell** (press the **Windows** key, type `PowerShell`, press **Enter**).

### 4.1 Install & Start Docker Desktop

```powershell
winget install -e --id Docker.DockerDesktop
```

- `winget`: Windows built-in package manager.
- `-e`: Exact match on the package ID.
- `--id Docker.DockerDesktop`: Installs Docker Desktop (which includes the Docker engine and `docker compose`).

After installation, open **Docker Desktop** from the Start menu and wait until the bottom-left status says **Engine running** (accept WSL 2 if prompted). Verify in PowerShell:

```powershell
docker version
docker run --rm hello-world
```

- `docker version`: Prints both **Client** and **Server** versions. If the **Server** section fails with a pipe error, Docker Desktop is not running yet.
- `docker run --rm hello-world`: Downloads a tiny 10 KB test image, prints `"Hello from Docker!"`, and `--rm` automatically deletes the temporary container when it exits.

### 4.2 Install the Google Cloud CLI (`gcloud`)

```powershell
winget install -e --id Google.CloudSDK
```

**Close PowerShell and open a new PowerShell window** (so Windows refreshes your `PATH`), then verify:

```powershell
gcloud --version
```

- Expected output: Prints `Google Cloud SDK ...` along with `bq`, `core`, and `gsutil` versions.

### 4.3 Install the Bigtable Tool (`cbt`)

```powershell
gcloud components install cbt
cbt version
```

- `gcloud components install cbt`: Downloads and installs Google's Bigtable CLI (`cbt`). Type `Y` when prompted.
- **Tip if running non-interactively on Windows:** If `gcloud` complains about bundled Python in non-interactive shells, run:
  ```powershell
  $env:CLOUDSDK_PYTHON = (gcloud components copy-bundled-python | Select-Object -Last 1)
  gcloud components install cbt --quiet
  ```
- `cbt version`: Confirms `cbt` is installed and prints its version and build timestamp.

### 4.4 Create a Working Lab Folder

```powershell
mkdir $HOME\gcp-lab
cd $HOME\gcp-lab
```

- `mkdir`: Creates a directory. `$HOME` is PowerShell's shortcut for your Windows user profile (e.g., `C:\Users\YourName`).
- `cd`: Changes your current working directory into that folder so all files (`schema.sql`, `Dockerfile`, `app.py`) stay organized in one place.

---

## 5. Part A: Cloud Spanner with Docker Emulator (SQL)

### Step A1: Start the Spanner Emulator Container

```powershell
docker run -d --name spanner-emulator -p 9010:9010 -p 9020:9020 gcr.io/cloud-spanner-emulator/emulator
```

| Piece | What It Does | Why We Use It |
|---|---|---|
| `docker run` | Creates and starts a new container from an image. | Launches the local Spanner emulator. |
| `-d` | Runs in **detached** (background) mode. | Keeps your PowerShell prompt free for commands. |
| `--name spanner-emulator` | Assigns a readable container name. | Lets us run `docker logs spanner-emulator` or `docker stop spanner-emulator` later instead of typing a random ID. |
| `-p 9010:9010` | Maps laptop port `9010` → container port `9010`. | Port `9010` is the **gRPC** endpoint used by Python/Java/Go client libraries. |
| `-p 9020:9020` | Maps laptop port `9020` → container port `9020`. | Port `9020` is the **REST** endpoint used by `gcloud`. |
| `gcr.io/cloud-spanner-emulator/emulator` | Official Google Spanner emulator image (~175 MB). | Downloaded automatically on first run. |

Verify the container is up:

```powershell
docker ps
```

- **Expected:** `spanner-emulator` shows `Up` under `STATUS` and `0.0.0.0:9010->9010/tcp, 0.0.0.0:9020->9020/tcp` under `PORTS`.

### Step A2: Point `gcloud` at the Emulator (Using a Named Profile)

Instead of overwriting your real Google Cloud settings, we create an isolated **`emulator`** configuration profile:

```powershell
gcloud config configurations create emulator
gcloud config set auth/disable_credentials true
gcloud config set project demo-project
gcloud config set api_endpoint_overrides/spanner http://localhost:9020/
```

| Command | What It Does | Why It Matters |
|---|---|---|
| `gcloud config configurations create emulator` | Creates and activates a separate settings profile named `emulator`. | Keeps your real GCP account settings isolated and safe. |
| `gcloud config set auth/disable_credentials true` | Tells `gcloud` not to send OAuth login tokens. | The local emulator has no login system. |
| `gcloud config set project demo-project` | Sets a local project name. | Any placeholder name works with the emulator. |
| `gcloud config set api_endpoint_overrides/spanner http://localhost:9020/` | Redirects all `gcloud spanner` API calls from `googleapis.com` to your local Docker container. | Note: `gcloud` prints a benign `WARNING: ... universe domain outside of the current config universe` — this is normal for `http://localhost:9020/`. |

Verify your active configuration:

```powershell
gcloud config configurations list
```

- **Expected:** `emulator` shows `IS_ACTIVE = True` and `PROJECT = demo-project`.

### Step A3: Create a Spanner Instance

```powershell
gcloud spanner instances create demo-instance --config=emulator-config --description="Demo instance" --nodes=1
```

| Flag | Meaning |
|---|---|
| `instances create demo-instance` | Creates a Spanner instance named `demo-instance` (compute + storage container for databases). |
| `--config=emulator-config` | Required special config name for the local emulator (on real GCP you use regional names like `regional-asia-south1`). |
| `--description="Demo instance"` | Human-readable label shown in lists and Console. |
| `--nodes=1` | Allocates 1 virtual node in the emulator (free locally). |

Verify:

```powershell
gcloud spanner instances list
```

- **Expected:**
  ```text
  NAME           DISPLAY_NAME   CONFIG           NODE_COUNT  PROCESSING_UNITS  STATE  INSTANCE_TYPE
  demo-instance  Demo instance  emulator-config  1           1000              READY
  ```

### Step A4: Define the Schema (`Customers` & `Orders`)

Write the SQL DDL to `schema.sql` using a PowerShell **here-string** (`@' ... '@` saves multi-line text literally without variable expansion; the closing `'@` must sit at column 1 on its own line):

```powershell
@'
CREATE TABLE Customers (
  CustomerId INT64 NOT NULL,
  Name STRING(100),
  Country STRING(50),
  SignupDate DATE
) PRIMARY KEY (CustomerId);

CREATE TABLE Orders (
  OrderId INT64 NOT NULL,
  CustomerId INT64 NOT NULL,
  OrderDate DATE,
  Amount FLOAT64,
  Status STRING(20),
  CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerId) REFERENCES Customers (CustomerId)
) PRIMARY KEY (OrderId);
'@ | Set-Content -Path schema.sql -Encoding ascii
```

- `Set-Content -Path schema.sql -Encoding ascii`: Saves plain ASCII text without a UTF-8 BOM (Byte Order Mark), which CLI parsers can otherwise choke on.

Now create the database and apply the schema:

```powershell
gcloud spanner databases create retail --instance=demo-instance --ddl-file=schema.sql
```

- `databases create retail`: Creates a database called `retail` inside `demo-instance`.
- `--ddl-file=schema.sql`: Executes the `CREATE TABLE` statements during database creation.

**Understanding the DDL:**
- `INT64`, `FLOAT64`, `DATE`, `STRING(100)`: Spanner GoogleSQL data types (`STRING(100)` caps text at 100 characters).
- `NOT NULL`: Rejects missing values.
- `PRIMARY KEY (...)`: **Mandatory on every Spanner table**—determines both uniqueness and physical row sorting/distribution.
- `CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerId) REFERENCES Customers (CustomerId)`: Enforces referential integrity so an order cannot reference a non-existent customer.

Verify the stored schema:

```powershell
gcloud spanner databases ddl describe retail --instance=demo-instance
```

- **Expected:** Prints both `CREATE TABLE Customers` and `CREATE TABLE Orders` definitions.

### Step A5: Insert Sample Data

Insert `Customers` first (because of the foreign key on `Orders`):

```powershell
$customers = @'
INSERT INTO Customers (CustomerId, Name, Country, SignupDate) VALUES
 (1, 'Asha Rao',     'India',     DATE '2023-06-10'),
 (2, 'Ben Carter',   'UK',        DATE '2023-08-21'),
 (3, 'Chen Li',      'Singapore', DATE '2023-11-02'),
 (4, 'Diana Lopez',  'USA',       DATE '2024-01-05'),
 (5, 'Ethan Brown',  'Australia', DATE '2024-02-14')
'@
gcloud spanner databases execute-sql retail --instance=demo-instance --sql="$customers"
```

- `$customers = @' ... '@`: Stores the multi-line SQL string in a PowerShell variable so the `gcloud` command remains readable.
- `DATE '2023-06-10'`: Spanner GoogleSQL typed date literal.
- **Expected:** `Statement modified 5 rows`

Now insert `Orders`:

```powershell
$orders = @'
INSERT INTO Orders (OrderId, CustomerId, OrderDate, Amount, Status) VALUES
 (101, 1, DATE '2024-01-05', 250.00, 'COMPLETED'),
 (102, 1, DATE '2024-01-20', 120.50, 'COMPLETED'),
 (103, 2, DATE '2024-01-22',  99.99, 'CANCELLED'),
 (104, 3, DATE '2024-02-02', 480.00, 'COMPLETED'),
 (105, 3, DATE '2024-02-18',  75.25, 'COMPLETED'),
 (106, 4, DATE '2024-02-20', 310.00, 'PENDING'),
 (107, 1, DATE '2024-02-25',  60.00, 'COMPLETED'),
 (108, 2, DATE '2024-03-03', 199.00, 'COMPLETED'),
 (109, 5, DATE '2024-03-10', 520.75, 'COMPLETED'),
 (110, 4, DATE '2024-03-15',  89.90, 'COMPLETED'),
 (111, 3, DATE '2024-03-21', 150.00, 'COMPLETED'),
 (112, 5, DATE '2024-03-28',  45.00, 'CANCELLED')
'@
gcloud spanner databases execute-sql retail --instance=demo-instance --sql="$orders"
```

- **Expected:** `Statement modified 12 rows`

### Step A6: Simple Analytical Queries

Create a reusable PowerShell helper function so you don't repeat the long `gcloud` prefix:

```powershell
function Run-Sql($q) { gcloud spanner databases execute-sql retail --instance=demo-instance --sql="$q" }
```

- `function Run-Sql($q) { ... }`: Defines a custom command for the current PowerShell session taking one SQL string `$q`.

**Query 1 — Total order count:**
```powershell
Run-Sql "SELECT COUNT(*) AS total_orders FROM Orders"
```
- **Expected:** `total_orders = 12`

**Query 2 — Orders grouped by status:**
```powershell
Run-Sql "SELECT Status, COUNT(*) AS cnt FROM Orders GROUP BY Status ORDER BY cnt DESC"
```
- **What it does:** Groups rows sharing the same `Status`, counts each bucket, and sorts highest count first (`DESC`).
- **Expected:**
  ```text
  Status     cnt
  COMPLETED  9
  CANCELLED  2
  PENDING    1
  ```

**Query 3 — Filter by date range (February 2024):**
```powershell
Run-Sql "SELECT OrderId, CustomerId, OrderDate, Amount FROM Orders WHERE OrderDate BETWEEN DATE '2024-02-01' AND DATE '2024-02-29' ORDER BY OrderDate"
```
- **Expected:** 4 rows (`OrderId` `104`, `105`, `106`, `107`).

### Step A7: Complex Operational Analytics Query (Revenue by Customer & Month)

```powershell
$revenue = @'
SELECT
  c.Name,
  FORMAT_DATE('%Y-%m', o.OrderDate) AS month,
  COUNT(*)                          AS orders,
  ROUND(SUM(o.Amount), 2)           AS revenue
FROM Orders AS o
JOIN Customers AS c ON c.CustomerId = o.CustomerId
WHERE o.Status = 'COMPLETED'
GROUP BY c.Name, month
ORDER BY month, revenue DESC
'@
Run-Sql $revenue
```

| SQL Clause | What It Does |
|---|---|
| `FROM Orders AS o JOIN Customers AS c ON c.CustomerId = o.CustomerId` | Links each order to its customer's name using short aliases `o` and `c`. |
| `WHERE o.Status = 'COMPLETED'` | Excludes cancelled and pending orders before grouping. |
| `FORMAT_DATE('%Y-%m', o.OrderDate)` | Converts `2024-02-18` into `'2024-02'` so orders aggregate by month. |
| `ROUND(SUM(o.Amount), 2)` | Sums revenue per `(Name, month)` and rounds to 2 decimal places. |
| `ORDER BY month, revenue DESC` | Displays oldest month first, and top earner first within each month. |

- **Verified Output:**
  ```text
  Name         month    orders  revenue
  Asha Rao     2024-01  2       370.5
  Chen Li      2024-02  2       555.25
  Asha Rao     2024-02  1       60
  Ethan Brown  2024-03  1       520.75
  Ben Carter   2024-03  1       199
  Chen Li      2024-03  1       150
  Diana Lopez  2024-03  1       89.9
  ```

This demonstrates **operational analytics**: running live `JOIN` + `GROUP BY` analytics directly on transactional data without waiting for an ETL export.

### Step A8: Strong Consistency Check (`UPDATE` + Immediate Query)

```powershell
Run-Sql "UPDATE Orders SET Status = 'COMPLETED' WHERE OrderId = 106"
Run-Sql "SELECT Status, COUNT(*) AS cnt FROM Orders GROUP BY Status ORDER BY cnt DESC"
```

- **Expected:** `Statement modified 1 row`, followed by `COMPLETED 10`, `CANCELLED 2` (`PENDING` is gone). Even across distributed servers in real GCP, the very next read sees committed writes immediately.

---

**Take a 15-minute break here.**

---

## 6. Part B: Cloud Bigtable with Docker Emulator (NoSQL)

### Step B1: Start the Bigtable Emulator Container

```powershell
docker run -d --name bigtable-emulator -p 8086:8086 google/cloud-sdk:emulators gcloud beta emulators bigtable start --host-port=0.0.0.0:8086
```

| Piece | What It Does |
|---|---|
| `google/cloud-sdk:emulators` | Google's multi-GB emulator image (first pull takes a few minutes to download and extract). |
| `gcloud beta emulators bigtable start` | The command executed *inside* the container to launch the Bigtable emulator process. |
| `--host-port=0.0.0.0:8086` | Binds to all container network interfaces (`0.0.0.0`) so Docker can forward laptop port `8086` into the container. |

Verify the container and its logs:

```powershell
docker ps --filter "name=bigtable-emulator"
docker logs bigtable-emulator
```

- **Expected in logs:** `[bigtable] Cloud Bigtable emulator running on [::]:8086`.

> **Optional Docker Compose shortcut** (save as `docker-compose.yml` in `$HOME\gcp-lab` to start both emulators with `docker compose up -d` and stop with `docker compose down`):
> ```yaml
> services:
>   spanner:
>     image: gcr.io/cloud-spanner-emulator/emulator
>     ports: ["9010:9010", "9020:9020"]
>   bigtable:
>     image: google/cloud-sdk:emulators
>     command: gcloud beta emulators bigtable start --host-port=0.0.0.0:8086
>     ports: ["8086:8086"]
> ```

### Step B2: Configure `cbt` to Talk to the Emulator

```powershell
$env:HOME = $HOME
$env:BIGTABLE_EMULATOR_HOST = "localhost:8086"
```

- **`$env:HOME = $HOME`** *(Critical on Windows!)*: PowerShell defines `$HOME`, but Windows does **not** set the `HOME` environment variable by default. Because `cbt` looks up `$env:HOME\.cbtrc`, omitting this causes `missing -project and -instance`.
- **`$env:BIGTABLE_EMULATOR_HOST = "localhost:8086"`**: Tells `cbt` (and client libraries) to connect to the local Docker emulator instead of Google Cloud. Set this in every new PowerShell window while using the emulator.

Create `$HOME\.cbtrc` so `cbt` knows the default project and instance without repeating `-project` and `-instance`:

```powershell
@"
project = demo-project
instance = demo-instance
"@ | Set-Content -Path "$HOME\.cbtrc" -Encoding ascii
```

Test connectivity:

```powershell
cbt ls
```

- **Expected:** Prints `-creds flag unset, will use gcloud credential` and returns cleanly with no tables yet (and **no** `missing -project and -instance` or connection error).

### Step B3: Create Table and Column Family

```powershell
cbt createtable events
cbt createfamily events cf
cbt ls events
```

- `cbt createtable events`: Creates an empty Bigtable table named `events`.
- `cbt createfamily events cf`: Declares a column family `cf`. Families must exist before writes; individual column qualifiers like `cf:action` or `cf:amount` are created on the fly when inserting rows.
- `cbt ls events`: Lists families and garbage-collection policies (`cf  {}` on the emulator).

### Step B4: Row-Key Design (Read Before Loading)

We design every row key as:

```text
<userId>#<timestamp as yyyyMMddHHmmss>
Example: user001#20240115100500
```

- **Bigtable stores rows sorted by row key**, like a phone book.
- Putting `userId` first groups all events for one user physically side by side → *"all events for `user001`"* is one contiguous scan.
- Fixed-width `yyyyMMddHHmmss` timestamps sort chronologically as plain text → *"between 10:10 and 10:40"* is a tight range scan.
- The `#` delimiter prevents `user001` from colliding with `user0011` during prefix scans.

### Step B5: Load 36 Sample Clickstream Events

```powershell
$users   = "user001","user002","user003"
$actions = "view","click","add_to_cart","purchase"
$start   = [datetime]"2024-01-15 10:00:00"

foreach ($u in $users) {
  for ($i = 0; $i -lt 12; $i++) {
    $ts     = $start.AddMinutes(5 * $i).ToString("yyyyMMddHHmmss")
    $action = $actions[$i % 4]
    $amount = 0
    if ($action -eq "purchase") { $amount = 10 * ($i + 1) }
    cbt set events "$u#$ts" "cf:action=$action" "cf:page=/product/$i" "cf:amount=$amount"
  }
}
```

- **What this loop does:** Writes 3 users × 12 events = **36 rows**, spaced 5 minutes apart starting `2024-01-15 10:00:00`.
- `$actions[$i % 4]`: Cycles through `view`, `click`, `add_to_cart`, `purchase`. Only `purchase` rows get a non-zero amount (`40`, `80`, `120`).
- `cbt set events "<rowkey>" "cf:col=val" ...`: Writes one row and three columns per call (~1–2 seconds per call).

### Step B6: Basic Bigtable Operations

**1. Exact single-row lookup (fastest operation in Bigtable):**
```powershell
cbt lookup events "user001#20240115100500"
```
- **Expected:** Prints row `"user001#20240115100500"` with `cf:action = "click"`, `cf:amount = "0"`, `cf:page = "/product/1"`.

**2. Prefix range scan (first 5 events for `user001`):**
```powershell
cbt read events "prefix=user001#" "count=5"
```
- `prefix=user001#`: Scans only keys starting with `user001#`.
- `count=5`: Stops after 5 rows.

**3. Count all rows in the table:**
```powershell
cbt count events
```
- **Expected:** `36`

**4. Count events for one user (client-side count):**
```powershell
(cbt read events "prefix=user001#" "columns=cf:action" | Select-String '^"user001#').Count
```
- `columns=cf:action`: Fetches only a single column to reduce network payload *(Note: `cbt` uses `columns=`, not `cols=`)*.
- `Select-String '^"user001#'`: Matches lines beginning with `"user001#` (`cbt read` wraps printed row keys in double quotes, so the `"` is required!).
- `.Count`: Counts matched lines in PowerShell.
- **Expected:** `12`

### Step B7: Time-Window Spend Aggregation (Client-Side Sum)

Question: *"How much did `user001` spend between 10:10 and 10:40 on 15 Jan 2024?"*

First inspect the raw range scan output:

```powershell
cbt read events "start=user001#20240115101000" "end=user001#20240115104000" "columns=cf:amount"
```

- `start=` is **inclusive** (`10:10:00`) and `end=` is **exclusive** (stops before `10:40:00`), returning 6 rows (`10:10` through `10:35`).

Now sum the extracted numbers in PowerShell:

```powershell
$total = (
  cbt read events "start=user001#20240115101000" "end=user001#20240115104000" "columns=cf:amount" |
  Select-String '^\s+"(\d+)"' |
  ForEach-Object { [int]$_.Matches[0].Groups[1].Value } |
  Measure-Object -Sum
).Sum
"Total spend for user001 (10:10-10:40): $total"
```

| Pipeline Stage | What It Does |
|---|---|
| `cbt read ... start= ... end= ... columns=cf:amount` | Server-side range scan returning only `user001`'s `cf:amount` cells in that 30-minute window. |
| `Select-String '^\s+"(\d+)"'` | Extracts indented quoted numbers like `    "40"` and captures digits inside group `1`. |
| `ForEach-Object { [int]... }` | Converts each captured string to an integer. |
| `Measure-Object -Sum` | Adds them up locally on your machine. |

- **Expected:** `Total spend for user001 (10:10-10:40): 120` (`40` at `10:15` + `80` at `10:35`).

### Step B8: Set a Garbage-Collection (Auto-Expiry) Policy

```powershell
cbt setgcpolicy events cf maxage=30d
cbt ls events
```

- `setgcpolicy ... maxage=30d`: Tells Bigtable to automatically expire and delete cell versions older than 30 days.
- **Expected:** `cf` shows `age() > 30d`.

---

## 7. Part C: Run Everything on Real Google Cloud + Dockerized Python App

> **Cost Warning:** Real Spanner and Bigtable instances bill **hourly** while they exist. Only run Part C when ready, keep it brief, and always run **Section 8 (Cleanup)** right afterward.

### Step C1: Where to Get Your GCP Details & Credentials (No Hardcoding!)

Never hardcode secrets or project IDs in your code. Instead, gather these from the **Google Cloud Console** (`https://console.cloud.google.com/`):

1. **Project ID & Billing:**
   - Look at the **Project Picker** dropdown in the top blue/white bar of Google Cloud Console → copy your **Project ID** (e.g. `upgradlabs-...` or create a new project and link an active **Billing Account** under **☰ → Billing**).
   - *(Tip: Setting a budget alert under **Billing → Budgets & alerts** notifies you by email, though alerts do not auto-stop billing.)*
2. **Enable the 3 Required APIs:**
   - Go to **☰ Navigation menu → APIs & Services → Library**.
   - Search for and click **Enable** on all three:
     1. **Cloud Spanner API** (`spanner.googleapis.com`)
     2. **Cloud Bigtable API** (`bigtable.googleapis.com`)
     3. **Cloud Bigtable Admin API** (`bigtableadmin.googleapis.com`) *(listed separately from Cloud Bigtable API!)*
3. **Create a Service Account & Save `gcp-credentials.json` (Default Credential File):**
   - Go to **☰ Navigation menu → IAM & Admin → Service Accounts → + Create service account**.
   - Give it a clear name (e.g., `spannerbigtable-demo`) and click **Create and continue**.
   - Under **Select a role**, add:
     - **Cloud Spanner Admin** (`roles/spanner.admin`) — *for creating/deleting lab instances & running queries*
     - **Bigtable Administrator** (`roles/bigtable.admin`) — *for creating/deleting lab instances & reading/writing rows*
     - *(Note: For production apps that only read/write existing databases, use least-privilege `Cloud Spanner Database User` + `Bigtable User`.)*
   - Click **Continue → Done**, then click the service account email → **Keys tab → Add key → Create new key → JSON → Create**.
   - Open the downloaded JSON file and paste its entire contents into **`gcp-credentials.json`** inside your lab folder (this file already contains your `project_id` so we don't hardcode it!).

> **Security Warning — Read Carefully:**
> Service account JSON keys **do not expire automatically** unless manually revoked or deleted. **NEVER upload `gcp-credentials.json` to GitHub, Git, cloud drives, or share it publicly.** If your folder uses Git, add `gcp-credentials.json` to `.gitignore`.

### Step C2: Authenticate `gcloud` Using `gcp-credentials.json`

Create a dedicated `gcp-demo` profile (or use `default`) and read your Project ID directly from `gcp-credentials.json`:

```powershell
$CRED_FILE = "$PWD\gcp-credentials.json"
$PROJECT = python -c "import json; print(json.load(open(r'$CRED_FILE'))['project_id'])"

gcloud config configurations create gcp-demo
gcloud auth activate-service-account --key-file="$CRED_FILE"
gcloud config set project $PROJECT
gcloud config list
```

- `gcloud auth activate-service-account --key-file=...`: Authenticates `gcloud` using your local JSON file without opening a browser.
- `$PROJECT = python -c ...`: Reads `project_id` dynamically from `gcp-credentials.json`.
- *(Alternative if your org blocks Service Account keys: run `gcloud config configurations activate default`, `gcloud auth login`, `gcloud auth application-default login`, and `gcloud config set project <YOUR_PROJECT_ID>`.)*

### Step C3: Cloud Spanner on Real Google Cloud

Check available regions and create the smallest provisioned Spanner instance (`100` processing units = 0.1 node):

```powershell
gcloud spanner instance-configs list --filter="name:regional-asia"
gcloud spanner instances create demo-instance --config=regional-asia-south1 --description="Demo instance" --processing-units=100
gcloud spanner instances list
```

- `--config=regional-asia-south1`: Creates the instance in Mumbai (`asia-south1`).
- `--processing-units=100`: Smallest provisioned Spanner capacity to keep demo costs minimal.
- **Expected:** `demo-instance` shows `STATE = READY`, `PROCESSING_UNITS = 100`, `INSTANCE_TYPE = PROVISIONED`.

Create the `retail` database and run **Step A5 to Step A8** from Part A:

```powershell
gcloud spanner databases create retail --instance=demo-instance --ddl-file=schema.sql
```

- Then run the exact `$customers`, `$orders`, `Run-Sql`, and `$revenue` commands from Part A—all SQL queries return the same verified results against live Google Cloud!

### Step C4: Cloud Bigtable on Real Google Cloud

First **unset the emulator variable** so `cbt` talks to real Google Cloud:

```powershell
Remove-Item Env:BIGTABLE_EMULATOR_HOST -ErrorAction SilentlyContinue
$env:HOME = $HOME
```

Create a 1-node Bigtable instance in Mumbai (`asia-south1-a`):

```powershell
gcloud bigtable instances create demo-bt --display-name="Demo Bigtable" --cluster-config="id=demo-bt-c1,zone=asia-south1-a,nodes=1"
gcloud bigtable instances list
```

- `--cluster-config="id=demo-bt-c1,zone=asia-south1-a,nodes=1"`: Bigtable instances hold clusters of nodes; 1 node is the minimum for standard SSD clusters.

Update `$HOME\.cbtrc` to point to your live project, `demo-bt`, and `gcp-credentials.json`:

```powershell
@"
project = $PROJECT
instance = demo-bt
creds = $CRED_FILE
"@ | Set-Content -Path "$HOME\.cbtrc" -Encoding ascii
```

- `creds = $CRED_FILE`: Tells `cbt` to authenticate using `gcp-credentials.json`.

Now run **Step B3 to Step B7** from Part B (`cbt createtable events`, `cbt createfamily events cf`, the 36-row PowerShell loop, `lookup`, `count`, and time-window total).
- **Note:** On live GCP, `cbt ls events` prints `GC Policy: <never>` initially (instead of `{}`), and loading 36 rows takes ~45–60 seconds because each `cbt set` is a live network call to Mumbai.

### Step C5: Package and Run a Dockerized Python App Against Live GCP

Save this as **`Dockerfile`** (no file extension) in your lab folder:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir google-cloud-spanner google-cloud-bigtable
COPY app.py .
CMD ["python", "app.py"]
```

| Line | What It Does |
|---|---|
| `FROM python:3.12-slim` | Starts from an official lightweight Python 3.12 Linux image. |
| `WORKDIR /app` | Sets `/app` as the working folder inside the container. |
| `RUN pip install --no-cache-dir ...` | Installs Google's official Spanner and Bigtable Python SDKs once at image build time. |
| `COPY app.py .` | Copies your application code into `/app` inside the image. |
| `CMD ["python", "app.py"]` | Default command executed when the container starts. |

Save this as **`app.py`** in the same folder:

```python
import os
from google.cloud import spanner, bigtable

project = os.environ["GOOGLE_CLOUD_PROJECT"]
spanner_instance = os.environ.get("SPANNER_INSTANCE_ID", "demo-instance")
bigtable_instance = os.environ.get("BIGTABLE_INSTANCE_ID", "demo-bt")

client = spanner.Client(project=project)
db = client.instance(spanner_instance).database("retail")
with db.snapshot() as snap:
    rows = list(snap.execute_sql("SELECT COUNT(*) FROM Orders"))
    print("Spanner orders:", rows[0][0])

bt = bigtable.Client(project=project)
table = bt.instance(bigtable_instance).table("events")
row = table.read_row(b"user001#20240115100500")
action = row.cells["cf"][b"action"][0].value.decode()
print("Bigtable action:", action)
```

- `os.environ["GOOGLE_CLOUD_PROJECT"]`: Reads project ID from environment variables so no project ID or secret lives in code.
- `db.snapshot()`: Opens a strongly consistent read-only Spanner snapshot.
- `table.read_row(b"user001#20240115100500")`: Direct key lookup (same as `cbt lookup`) using byte strings (`b"..."`).
- Credentials are loaded automatically from `GOOGLE_APPLICATION_CREDENTIALS`.

Build and run the container against **real GCP** (mounting `gcp-credentials.json` read-only at runtime—never baking it into the image!):

```powershell
docker build -t lab-app .

docker run --rm `
  -v "${PWD}\gcp-credentials.json:/key.json:ro" `
  -e GOOGLE_APPLICATION_CREDENTIALS=/key.json `
  -e GOOGLE_CLOUD_PROJECT=$PROJECT `
  lab-app
```

- `-v "${PWD}\gcp-credentials.json:/key.json:ro"`: Mounts your local credential file into `/key.json` inside the container as **read-only (`:ro`)**, keeping secrets out of the Docker image layers.
- `-e GOOGLE_APPLICATION_CREDENTIALS=/key.json`: Tells Google Cloud SDKs where to read credentials.
- **Verified Output:**
  ```text
  Spanner orders: 12
  Bigtable action: click
  ```
- *(Note: If Cloud Monitoring API is disabled on your project, `google-cloud-bigtable` prints a harmless warning that client-side metrics could not be exported; your data read still succeeds.)*

*(Bonus — Running the exact same `lab-app` container against local Docker emulators from Part A/B instead of GCP:)*
```powershell
docker run --rm `
  -e SPANNER_EMULATOR_HOST=host.docker.internal:9010 `
  -e BIGTABLE_EMULATOR_HOST=host.docker.internal:8086 `
  -e GOOGLE_CLOUD_PROJECT=demo-project `
  -e BIGTABLE_INSTANCE_ID=demo-instance `
  lab-app
```

---

## 8. Cleanup (Docker & Real Google Cloud)

Run **both** cleanup sections when you finish so local containers are removed and **GCP hourly billing stops immediately**.

### 8.1 Docker Cleanup (Local Laptop)

```powershell
docker stop spanner-emulator bigtable-emulator
docker rm spanner-emulator bigtable-emulator
docker rmi lab-app
```

- `docker stop`: Gracefully halts running emulator containers.
- `docker rm`: Deletes the stopped containers (emulator data is in-memory and disappears).
- `docker rmi lab-app`: Removes the `lab-app` image you built.
- *(If you used Docker Compose: run `docker compose down`.)*

Verify no lab containers remain and clean up local session state:

```powershell
docker ps -a --filter "name=emulator"
Remove-Item Env:BIGTABLE_EMULATOR_HOST -ErrorAction SilentlyContinue
Remove-Item "$HOME\.cbtrc" -ErrorAction SilentlyContinue
```

### 8.2 Real Google Cloud Cleanup (Stops Hourly Billing!)

```powershell
gcloud spanner databases delete retail --instance=demo-instance --quiet
gcloud spanner instances delete demo-instance --quiet
gcloud bigtable instances delete demo-bt --quiet
```

- `--quiet`: Skips interactive confirmation prompts so deletion runs immediately.
- Deleting `demo-instance` and `demo-bt` **stops all Spanner and Bigtable hourly charges**.

Verify zero paid instances remain and switch back to your default `gcloud` profile:

```powershell
gcloud spanner instances list
gcloud bigtable instances list
gcloud config configurations activate default
```

- **Expected:** Both `list` commands print `Listed 0 items.`
- **Keep `gcp-credentials.json` safe:** Do **not** upload `gcp-credentials.json` to GitHub, any public repository, or shared drive. Keep it strictly local (or revoke the key in **IAM & Admin → Service Accounts → Keys** when you no longer need it).

---

## 9. Troubleshooting

| Symptom | Likely Cause | Verified Fix |
|---|---|---|
| `error during connect ... dockerDesktopLinuxEngine` | Docker Desktop is not running | Start **Docker Desktop** from the Start menu and wait for **Engine running** |
| `gcloud components install cbt` fails in non-interactive shell | Bundled Python lock | Run `$env:CLOUDSDK_PYTHON = (gcloud components copy-bundled-python \| Select-Object -Last 1)` first |
| `cbt` prints `missing -project and -instance` on Windows | Windows does not set `$env:HOME`, so `cbt` skips `"$HOME\.cbtrc"` | Run `$env:HOME = $HOME` in your PowerShell session |
| `cbt` prints `unknown arg key "cols"` | Wrong argument name | Use **`columns=cf:action`** instead of `cols=` |
| `(cbt read ... \| Select-String '^user001#').Count` returns `0` | `cbt read` wraps row keys in double quotes | Use `Select-String '^"user001#'` (include the leading `"`) |
| `cbt` hangs or gets connection refused | Emulator stopped or `$env:BIGTABLE_EMULATOR_HOST` missing/stale | Check `docker ps`; set `$env:BIGTABLE_EMULATOR_HOST = "localhost:8086"` for emulator or `Remove-Item Env:BIGTABLE_EMULATOR_HOST` for real GCP |
| Spanner warning about `universe domain` when setting endpoint | Normal warning when overriding endpoint to `http://localhost:9020/` | Safe to ignore on the `emulator` profile |
| Foreign key error on `Orders` insert | Inserted `Orders` before `Customers` | Insert `Customers` first |
| `SERVICE_DISABLED` / `PERMISSION_DENIED` on real GCP | One of the 3 APIs is not enabled (`bigtableadmin.googleapis.com` is separate from `bigtable.googleapis.com`) | Enable **Cloud Spanner API**, **Cloud Bigtable API**, and **Cloud Bigtable Admin API** in Console Library |
| `403 Cloud Monitoring API` warning from Python `lab-app` | Cloud Monitoring API disabled on lab project | Harmless for this lab; `Bigtable data operations are not affected` |

---

## 10. Cheat Sheet & Practice Exercises with LLM Prompts

### Quick Comparison Cheat Sheet

| Dimension | **Cloud Spanner** | **Cloud Bigtable** |
|---|---|---|
| **Data Model** | Relational tables + foreign keys | Wide-column NoSQL key-value store |
| **Query Language** | Full GoogleSQL (`JOIN`, `GROUP BY`, `SUM`) | Row-key lookup & prefix/range scans (`cbt`, client APIs) |
| **Indexed By** | Primary key + secondary indexes | **Row key only** |
| **Strength** | Global ACID transactions & strong consistency | Massive write/read throughput at <10ms latency |
| **Aggregations** | Inside the database | Client-side code, Dataflow, or BigQuery |
| **Primary Design Focus** | Normalized schema + non-hotspotting primary key | **Row-key design** matching your exact query pattern |
| **Typical Workload** | Orders, payments, inventory, operational analytics | Clickstream, IoT telemetry, logs, ML feature stores |

### Practice Exercises

**Spanner**
1. Find the customer with the highest total completed revenue (`ORDER BY total DESC LIMIT 1`).
2. List customers with zero orders in March 2024 *(hint: `LEFT JOIN` + `IS NULL`)*.
3. Add a `Region` column: `gcloud spanner databases ddl update retail --instance=demo-instance --ddl="ALTER TABLE Customers ADD COLUMN Region STRING(30)"`.
4. Compute average order value per customer country.

**Bigtable**
1. Fetch all events for `user002` between `10:30` and `10:50`.
2. Count how many `purchase` events `user003` has across all timestamps.
3. Create a second table with reversed key `<timestamp>#<userId>` and observe why *"all events for `user001`"* now requires scanning all users.
4. Add a second column family `meta` (`cbt createfamily events meta`) and write a `meta:device=mobile` column.

### Useful LLM Prompts for Learning & Debugging

- *"Explain each flag in this `docker run` command for a beginner: `(paste command)`."*
- *"I got this PowerShell / gcloud / cbt error: `(paste exact error)`. What caused it and how do I fix it?"*
- *"Write a Spanner GoogleSQL query using this schema `(paste schema.sql)` to find the top 3 customers by completed revenue."*
- *"Review this Bigtable row-key design `(paste key format)`—could it create a write hotspot, and what queries will be fast or slow?"*
- *"Convert this PowerShell `cbt` loop into a Python script using `google-cloud-bigtable` batch mutations (`mutate_rows`)."*

Always test LLM-generated commands on the **free Docker emulators** first before running them against real Google Cloud.
