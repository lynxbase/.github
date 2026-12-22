# LynxDB

LynxDB is an open-source, S3-native search and analytics database for logs, security data lakes, and AI telemetry, shipped as a single static Go binary.

Object storage is cheap enough to keep everything, but Parquet and Iceberg have no text indexes: finding a `trace_id`, an IP, or an error string means scanning terabytes from S3. Search clusters solve lookups with expensive SSD fleets, while columnar OLAP databases expect fixed upfront schemas that break on dynamic JSON and drag multi-megabyte LLM prompts or raw log lines through analytical scans. Teams end up running two systems for the same data.

LynxDB puts inverted text search, BM25 ranking, and vectorized columnar analytics in one engine built for S3 and local NVMe:

- Stores data directly on S3-compatible object storage using conditional-write manifests and a local RAM + NVMe cache, with no JVM, ZooKeeper, etcd, or external metastore. The same binary runs over local disk or `stdin`.
- Ingests JSON and OpenTelemetry logs and traces without upfront schemas, shredding fields into typed columns and isolating large text or prompt blobs out of the analytical scan path.
- Queries existing Parquet and Apache Iceberg tables on S3 in place, with optional 3-6% sidecar search indexes to skip non-matching pages without duplicating the lake.
- Runs OpenSearch PPL and analytical SQL on the same engine via CLI, HTTP, and a built-in MCP server for AI agents.

The single-node columnar engine, JSON shredder, token indexes, and PPL runtime are available today in [lynxbase/lynxdb](https://github.com/lynxbase/lynxdb) under Apache 2.0. Native S3 storage, Parquet/Iceberg sidecar indexing, SQL, BM25, and MCP are in active development.

[Repository](https://github.com/lynxbase/lynxdb) · [Documentation](https://docs.lynxdb.org/) · [Benchmarks](https://benchmark.lynxdb.org/systems) · [Releases](https://github.com/lynxbase/lynxdb/releases) · [Discord](https://discord.gg/RgggCFdgWK)
