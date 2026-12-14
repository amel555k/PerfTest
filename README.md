# E-Store API Performance Test

## 1. Introduction

This project compares three implementations of the same e-store REST API:

- **Spring Boot** (`spring-server`, port `8081`)
- **Python / FastAPI** (`python-server`, port `8082`)
- **ASP.NET Core** (`csharp-server`, port `8083`)

All three services use PostgreSQL and are intended to implement the same API contract and business rules. The project uses k6 to generate a mixed e-store workload and Docker Compose to run one implementation at a time with configurable CPU limits. A Grafana service is included in Compose, and saved benchmark charts are in [`results/grafana-screenshots/`](results/grafana-screenshots/).

## 2. API rules

The full contract is documented in [`docs/api.md`](docs/api.md). These are the shared rules each implementation is expected to follow:

- Base URLs are `http://localhost:8081` (Spring), `:8082` (Python), and `:8083` (C#).
- Requests and responses use UTF-8 JSON, `camelCase` field names, integer IDs, numeric prices with two decimal places, and ISO 8601 timestamps. Authentication is not required.
- All implementations use the existing PostgreSQL schema from `db/init.sql`; the ORM must not create or alter the schema.
- The database is initialized with 10,000 products. Product listing is sorted by ascending ID; pagination is zero-based, with a default size of 20 and a maximum of 100.
- Product search is case-insensitive over name and description. Category statistics return product counts, average prices rounded to two decimals, and total stock.
- Order creation is transactional: validate the request and stock, use prices from the database, calculate the total, decrement stock, and insert the order and its items. A failed operation must not leave partial writes. Duplicate product IDs in one order are invalid.
- All errors use `{ "error": "message" }`. Invalid input returns `400`, missing products or orders return `404`, and insufficient stock returns `409`.
- The connection pool is capped at 10, caching is disabled, and test-time logging should not exceed `INFO`.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/products?page=&size=&category=` | Paginated product list and optional category filter |
| `GET` | `/products/{id}` | Get one product |
| `GET` | `/products/search?q=&page=&size=` | Search products |
| `GET` | `/stats/categories` | Product statistics by category |
| `POST` | `/orders` | Create an order |
| `GET` | `/orders/{id}` | Get one order with its items |

## 3. How to run

### Prerequisites

Install Docker with the Compose plugin, k6, `curl`, `jq`, and the usual Bash command-line utilities.

### Run one API

Start PostgreSQL, then start the desired API profile:

```bash
docker compose up -d --wait postgres

# Choose one implementation:
APP_CPUS=2 docker compose --profile spring up -d --build spring-server
APP_CPUS=2 docker compose --profile python up -d --build python-server
APP_CPUS=2 docker compose --profile csharp up -d --build csharp-server
```

The services are available on their ports listed above. Check that the selected service is ready:

```bash
curl http://localhost:8081/health
```

Change the port to `8082` or `8083` for Python or C#. The Compose resource limits give each API 1 GB of memory; `APP_CPUS` sets its CPU limit.

### Run a k6 load test

Run the same workload against the selected API, setting its base URL and output file:

```bash
BASE_URL=http://localhost:8081 \
VUS=50 DURATION_S=120 WARMUP_S=30 \
OUT=results/spring-manual.json \
k6 run k6/load.js
```

Use the corresponding port and output filename for the other implementations. The workload warms up for 30 seconds, then runs with 50 virtual users for 120 seconds. During the measured phase it mixes product listing (35%), product retrieval (30%), search (15%), category statistics (5%), and order creation (15%). The script accepts `201` and `409` for order creation; an expected insufficient-stock response is not counted as an HTTP request failure.

### Run the benchmark matrix

The benchmark script runs one server at a time, resets the Compose stack and database between runs, waits for `/health`, invokes k6, and writes JSON results and a `summary.csv`:

```bash
SERVERS="spring python csharp" CPUS_LIST="1 2 4" RUNS=1 \
  ./scripts/run-benchmark.sh
```

By default, the script tests Spring only, with CPU limits of 1, 2, and 4 and one run per limit. It also supports `DURATION_S`, `WARMUP_S`, and `VUS` environment variables. Results are saved under a timestamped directory in `results/`. The script brings the stack down with volumes on exit, so the database is reset for the next run.

### Start Grafana

```bash
docker compose up -d --wait postgres grafana
```

Open [http://localhost:3000](http://localhost:3000) and sign in with the Compose defaults (`admin` / `admin`). The repository does not provision a Grafana data source or dashboards, so use the committed chart screenshots in [`results/grafana-screenshots/`](results/grafana-screenshots/) to view the recorded visualizations.

To stop services, run `docker compose down`. To remove the database volume and initialize the database again on the next start, run `docker compose down -v`.

## 4. Results

The committed results are one 120-second measured run at each CPU limit, with 50 virtual users and a 30-second warm-up. Each run was performed sequentially against one API. The source CSVs and per-run JSON files are in:

- C#: [`results/20261122-181338/`](results/20261122-181338/)
- Spring: [`results/20261122-182732/`](results/20261122-182732/)
- Python: [`results/20261122-184127/`](results/20261122-184127/)

All latencies are in milliseconds. Higher RPS is better; lower latency percentiles are better.

| CPU limit | API | Requests | RPS | Average | p95 | p99 | Maximum | Failed rate |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | C# | 60,261 | 502.18 | 99.45 | 167.87 | 195.77 | 364.44 | 0% |
| 1 | Spring | 51,366 | 428.05 | 116.66 | 217.54 | 293.60 | 578.73 | 0% |
| 1 | Python | 33,554 | 279.62 | 178.73 | 275.27 | 411.25 | 702.45 | 0% |
| 2 | C# | 62,555 | 521.29 | 95.79 | 165.94 | 191.12 | 336.62 | 0% |
| 2 | Spring | 52,769 | 439.74 | 113.61 | 210.00 | 277.92 | 573.41 | 0% |
| 2 | Python | 33,854 | 282.12 | 177.12 | 595.10 | 955.12 | 1,549.26 | 0% |
| 4 | C# | 64,232 | 535.27 | 93.28 | 161.57 | 185.63 | 322.43 | 0% |
| 4 | Spring | 52,815 | 440.13 | 113.46 | 205.88 | 269.99 | 506.23 | 0% |
| 4 | Python | 34,951 | 291.26 | 171.60 | 701.55 | 1,107.84 | 1,451.66 | 0% |

The percentage comparisons below express **RPS gain / latency reduction** for the first API relative to the second:

| CPU limit | C# vs Spring (RPS / p95 / p99) | C# vs Python (RPS / p95 / p99) | Spring vs Python (RPS / p95 / p99) |
|---:|---|---|---|
| 1 | +17.3% / 22.8% / 33.3% | +79.6% / 39.0% / 52.4% | +53.1% / 21.0% / 28.6% |
| 2 | +18.5% / 21.0% / 31.2% | +84.8% / 72.1% / 80.0% | +55.9% / 64.7% / 70.9% |
| 4 | +21.6% / 21.5% / 31.2% | +83.8% / 77.0% / 83.2% | +51.1% / 70.7% / 75.6% |

The failed rate is the k6 HTTP failure metric; `409 Conflict` is explicitly treated as an expected status for order requests. It does not mean every attempted order was created.

### Grafana screenshots

<table>
  <tr>
    <td><img src="results/grafana-screenshots/01_ukupni_zahtjevi_1cpu.png" alt="Ukupni zahtjevi na jednom CPU jezgru" width="100%"></td>
    <td><img src="results/grafana-screenshots/02_ukupni_zahtjevi_2cpu.png" alt="Ukupni zahtjevi na dva CPU jezgra" width="100%"></td>
    <td><img src="results/grafana-screenshots/03_ukupni_zahtjevi_4cpu.png" alt="Ukupni zahtjevi na četiri CPU jezgra" width="100%"></td>
  </tr>
  <tr>
    <td><img src="results/grafana-screenshots/04_rps_po_cpu.png" alt="Propusnost po broju CPU jezgara" width="100%"></td>
    <td><img src="results/grafana-screenshots/05_p95_latencija_po_cpu.png" alt="p95 latencija po broju CPU jezgara" width="100%"></td>
    <td><img src="results/grafana-screenshots/06_vremenski_trend_rps_2cpu.png" alt="Vremenski trend propusnosti na dva CPU jezgra" width="100%"></td>
  </tr>
</table>

## 5. Conclusion

In these runs, C# achieved the highest throughput and lowest latency at every CPU limit. Compared with Spring, its throughput advantage grew from 17.3% at one CPU to 21.6% at four CPUs, while p99 latency stayed about 31–33% lower. Spring consistently outperformed Python in throughput. Python's tail latency increased sharply at two and four CPUs, despite a modest throughput increase.

These are indicative results, not a statistically conclusive ranking: each configuration was run only once. The database schema and product count are shared, but `db/init.sql` generates random product prices and stock on initialization, so each reset does not guarantee identical data. Repeated runs with controlled, identical seed data would make the comparison more reliable.
