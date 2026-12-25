# LynxDB

LynxDB is an open-source, S3-native search and analytics database for logs, security events, and AI telemetry. Run SQL or OpenSearch PPL on local files, stdin, Parquet files on S3, or Apache Iceberg tables. The same binary can run a single query and exit or stay up as a server.

[Website](https://lynxdb.org/) · [Documentation](https://docs.lynxdb.org/) · [Benchmarks](https://benchmark.lynxdb.org/systems) · [Engineering blog](https://lynxdb.org/blog/)

## Check a live incident against the archive

A burst of HTTP 403 responses hits your gateway. Which services are denying requests? Start with a local JSON log. Each line contains a `service` name and a numeric HTTP `status`.

```sh
denied='where status = 403 | stats count() as denied by service'
lynxdb query --file gateway.ndjson "$denied"
```

Now check whether the same services saw denials before the rollout. Point the same query at a day's worth of Parquet in your bucket. Use a build from `main` for `--lake`, SQL, and S3 storage. Set your AWS region and replace the example path with a prefix you can read.

```sh
lake=s3://example-audit/gateway/day=2026-12-21/
lynxdb query --lake "$lake" "$denied"
```

The CLI reads the archive in place. You can run the comparison without importing the data or starting a cluster.

## What makes a lookup fast?

For repeated searches, `lynxdb index-lake` builds optional indexes on local disk or under a separate S3 prefix. When you search for a trace ID, the index rules out blocks that cannot contain it. LynxDB can then read just the candidate Parquet pages. The original objects stay available to every other tool that reads the lake.

In a test over one million OpenTelemetry events in 20 Parquet files on S3, a trace lookup took **199 ms** with indexes on local NVMe and **335 ms** scanning raw Parquet. Both figures are warm CLI medians over seven runs on an AWS `m7gd.2xlarge`. With a cold cache, fetching indexes from S3 cost more time than scanning the raw files.

## When the data keeps arriving

Run `lynxdb server` to ingest JSON and OpenTelemetry logs, search them in the Web UI, and share queries over HTTP. The server turns JSON fields into typed columns so a count by service can leave large log messages and model prompts unread. Engineers and agents can inspect the available fields in `system.columns` before writing a query.

Keep everything on local disk, move older partitions to S3, or use S3 as primary storage with RAM and NVMe caches. If your pipeline already writes Parquet to S3, a background indexer can follow SQS or Kafka events and index new files as they arrive.

[Apache 2.0 repository](https://github.com/lynxbase/lynxdb) · [Releases](https://github.com/lynxbase/lynxdb/releases) · [Discord](https://discord.gg/RgggCFdgWK) · [Bluesky](https://bsky.app/profile/lynxdb.bsky.social) · [X (Twitter)](https://x.com/lynxdbhq)
