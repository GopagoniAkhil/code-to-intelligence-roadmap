# 06 · Data Engineering

Data engineering builds reliable systems that move, validate and store data so other teams can use it. Unlike a one-off notebook, a production pipeline needs to run repeatedly, handle failures and make its output trustworthy.

## Roadmap
| Phase | Concepts | Hands-on |
| --- | --- | --- |
| Extract | CSV/JSON, HTTP APIs, relational database queries, files | Collect daily synthetic orders |
| Transform | Parsing, type conversion, null handling, deduplication, schema validation, join, aggregation | Validate orders and calculate daily sales |
| Load | Transactions, bulk loading, idempotency, incremental watermarks | Upsert into SQLite or PostgreSQL |
| Model | Fact/dimension tables, grain, keys, history, snapshots | Create daily reporting tables |
| Orchestrate | DAG, dependencies, scheduling, retry, backfill, alerts | Schedule a daily pipeline |
| Scale | Parquet, columnar storage, partitions, Spark and distributed joins, shuffle | Process partitioned files |
| Advanced | Streaming, event time, offsets, replay, CDC, schema evolution, lineage | Design a replayable event pipeline |

ETL transforms before loading into the destination. ELT loads then transforms in the destination. Neither is universally better. OLTP databases prioritize transactions; OLAP systems prioritize analytical workloads. A data lake stores files; warehouses organize data for analytics; a lakehouse uses table formats and metadata to bring more database-style management to data lake storage.

## Lab — idempotent ingestion (standard library)
```python
import sqlite3
from decimal import Decimal

rows = [
    ("o-1","2026-01-01", "12.50"),
    ("o-2","2026-01-01", "20.00"),
    ("o-1","2026-01-01", "12.50") # duplicate
]
with sqlite3.connect("orders.db") as con:
    con.execute("""CREATE TABLE IF NOT EXISTS orders(
        id TEXT PRIMARY KEY, day TEXT NOT NULL, cents INTEGER NOT NULL
        CHECK(cents >= 0))""")
    cleaned = [(i,d,int(Decimal(a)*100)) for i,d,a in rows]
    con.executemany("""INSERT INTO orders VALUES (?,?,?)
        ON CONFLICT(id) DO UPDATE SET day=excluded.day, cents=excluded.cents""",
        cleaned)
    print(con.execute("SELECT day,SUM(cents) FROM orders GROUP BY day").fetchall())
```
For this fixture the expected sum is 3250 cents; rerun does not duplicate orders. Real systems should validate date, currency precision and amount, and define what to do on conflicting versions, late arrivals and deletes. An upsert alone is not a complete exactly-once guarantee; checkpoints and a transactional sink matter.

## Reliability checklist
- Define the grain and stable keys. Test uniqueness, not-null, ranges, referential integrity and freshness.
- Separate raw, validated and serving layers; record input counts, rejected counts and output counts.
- Track versions, schema changes, source and transformation lineage; document sensitive fields.
- Decide how to retry and backfill; test a mid-run failure and rerun without duplicates.
- Measure lag, throughput, cost and completeness. Use least-privilege access and privacy-safe sample data.
- Use streaming only when latency requirements justify its operational complexity.

## Interview prompt
How would you load only yesterday's records without losing late updates? Use a watermark or change tracking with a lookback/overlap, deduplicate using stable keys and update order, upsert transactionally, and advance the checkpoint only after success.

- [Apache Airflow concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)
- [Apache Spark SQL guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Parquet format](https://parquet.apache.org/docs/)
