# Anton Kvetinski

**Senior Backend Engineer | Distributed Systems & ML Infrastructure**

Go · Python · Rust · Kafka · MLflow · Kubernetes

I build backend and distributed systems that remain understandable under pressure. My production work spans fintech, betting, crypto trading, and logistics.

In my independent ML infrastructure projects, I focus on keeping decisions reproducible as models change, events arrive out of order, and labels come in late.

## Selected production impact

- At **Ozon**, I profiled and optimized concurrent request paths, cutting average latency by **35%** in supply chain services processing **10,000+ orders a day**.
- At **Cyber.bet**, I designed and scaled Go services for wallets and payments. The platform peaked at **~8,000 requests per second**.
- I built Go services for a crypto futures platform handling **~1,000 requests per second**.

## Featured project

### [FraudWatch](https://github.com/kvetinski/fraudwatch) — streaming fraud scoring

**Can we reconstruct a decision using only what the system knew at the time?**

In this local pipeline, a Go API ingests transactions. Python workers consume Kafka events and store each decision in PostgreSQL with its exact MLflow model version.

- I verify **point-in-time features** against an independent offline implementation and match delayed labels to earlier decisions.
- **Out-of-order events** pause scoring for the affected terminal. A verified replay can correct a decision while preserving the original for audit.
- If a worker crashes between the database write and the **Kafka offset commit**, the worker handles redelivery without duplicating the decision.

[Go outbox publisher](https://github.com/kvetinski/fraudwatch/blob/master/services/ingestion/cmd/ingestion/outbox.go) · [Python recovery test](https://github.com/kvetinski/fraudwatch/blob/master/tests/test_scoring_recovery.py) · [Replay and evaluation](https://github.com/kvetinski/fraudwatch#historical-replay-and-evaluation) · [Current limitations](https://github.com/kvetinski/fraudwatch#current-limitations)

## More systems work

### [Pulse](https://github.com/kvetinski/pulse) — distributed gRPC load testing in Rust

I built a Rust/Tokio engine that distributes jobs through Kafka and uses bounded queues to control load. Redis fencing blocks stale schedulers from updating shared state. A worker crash can still cause duplicate gRPC calls.

[Local demo](https://github.com/kvetinski/pulse#five-minute-local-demo) · [Lease recovery tests](https://github.com/kvetinski/pulse/blob/master/tests/redis_coordination.rs) · [Architecture decisions](https://github.com/kvetinski/pulse/tree/master/docs/adr)

### [LineRate](https://github.com/kvetinski/line_rate) — Go and Rust performance experiments

I compared buffered I/O and `mmap` for counting unique IPv4 addresses in large files on Linux. The benchmarks show when worker-local sets justify their memory cost by reducing contention.

[Benchmark methodology](https://github.com/kvetinski/line_rate/blob/master/docs/benchmark_methodology.md) · [Results and provenance](https://github.com/kvetinski/line_rate/blob/master/results/curated/metadata.md)

### [NYC taxi trip duration](https://github.com/kvetinski/mlops) — MLOps

I built [Prefect workflows](https://github.com/kvetinski/mlops/blob/main/module03/pipeline.py), [a FastAPI inference service](https://github.com/kvetinski/mlops/blob/main/module04/api.py), [Evidently drift checks](https://github.com/kvetinski/mlops/tree/main/module05), and [CI tests for batch scoring](https://github.com/kvetinski/mlops/tree/main/module06).

## Engineering approach

> Bound the work. Define the failure semantics. Instrument the system. Measure before optimizing.

- Treat retries as additional load and define which operations are safe to repeat.
- Track queue depth, consumer lag, and latency to detect overload.
- Preserve benchmark inputs and configuration so others can reproduce the results.

## Core technologies

| Area                       | Tools                                                  |
| -------------------------- | ------------------------------------------------------ |
| Languages and runtime      | Go, Python, Rust, Tokio                                |
| Services and data          | gRPC, REST, Kafka, NATS, Redis, PostgreSQL, ClickHouse |
| ML infrastructure          | MLflow, Prefect, FastAPI, Evidently                    |
| Platform and observability | Kubernetes, Docker, Prometheus, Grafana, OpenTelemetry |

## Contact

Open to ML platform, MLOps, backend, distributed systems, and infrastructure roles.

[anton.kvetinski13@gmail.com](mailto:anton.kvetinski13@gmail.com)
