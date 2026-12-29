# Prefect Cookbook — orchestrate repeatable data pipelines and scheduled flows

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Prefect cookbook** for workflow orchestration, schedules, and deployments. Patterns are drawn from the ZQM fleet's Prefect 3.9.0 installs (Node-1 on port 4300, Node-3 on port 4200) (as of Oct 2026; verify against the current fleet) and its scheduled dlt flow. It is intended for Data engineers who orchestrate geospatial pipelines with retries and schedules. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public. Patterns 01–03 remain design-only. Pattern 04 has a passing exact-head CI runtime contract for its synthetic Prefect + dlt + local DuckDB path; this does not validate worker deployment, Postgres, or production fleet behavior.

**What this repository is:** Prefect patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Data engineers who orchestrate geospatial pipelines with retries and schedules.

## Prerequisites

- Prefect 3.9.0
- Python 3.11+
- Postgres or DuckDB as a flow destination (see dlt-cookbook)

## Quickstart

The only runtime-tested repository path is pattern 04, which runs a synthetic dlt flow into a local DuckDB file. From the repository root:

```bash
python -m pip install -r requirements-test.txt
python -m pytest -q
python examples/04-dlt-flow/dlt_flow.py
```

Expected result: the flow replaces the local synthetic table, then verifies 20 rows and 20 distinct IDs; the repeat-run test checks that the count does not double. The passing exact-head CI evidence recorded Python 3.11.17, Prefect 3.9.0, dlt 1.31.0, and DuckDB 2.0.0. This is a local DuckDB contract only; it does not validate Prefect server/worker deployment, Postgres, or production scheduling. The script writes a local database artifact; remove that artifact after confirming it is not needed. Patterns 01–03 remain design-only.

## Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-first-flow](examples/01-first-flow/README.md) | Written (design-only) | Writing and running a first flow with retries |
| 02 | [02-schedules](examples/02-schedules/README.md) | Written (design-only) | Scheduled flows and cron-style triggers |
| 03 | [03-deployments](examples/03-deployments/README.md) | Written (design-only) | Deploying flows as services with work pools |
| 04 | [04-dlt-flow](examples/04-dlt-flow/README.md) | Runtime-tested in CI (local DuckDB only) | A Prefect-scheduled dlt pipeline over synthetic data with destination-count and repeat-run assertions |

## Repository layout

```text
prefect-cookbook/
├── .github/workflows/dlt-example.yml  # isolated synthetic runtime contract
├── examples/
│   └── 04-dlt-flow/                   # Prefect + dlt + local DuckDB example
├── tests/test_dlt_flow.py             # destination count and repeat-run assertions
├── requirements-test.txt              # bounded test/runtime dependencies
├── README.md
└── LICENSE
```

## Validation

Run the bounded local runtime contract from the repository root:

```bash
python -m pip install -r requirements-test.txt
python -m pytest -q
```

The test uses synthetic rows and a temporary local DuckDB file. The verified CI combination is Python `3.11.17`, Prefect `3.9.0`, dlt `1.31.0`, and DuckDB `2.0.0`, pinned in `requirements-test.txt`. A passing run validates this local example on that runner only; it does not validate a Prefect server, worker deployment, Postgres destination, production fleet, or scheduled production flow.

## Roadmap

- Add bounded runtime contracts for patterns 01–03 only after their prerequisites and expected behavior are explicit.
- Extend pattern 04 beyond local DuckDB only when a disposable Prefect server/worker or external destination can be tested safely.
- Keep production fleet deployment and scheduled-flow claims separate from local CI evidence.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## More from this series

- [dlt-cookbook](https://github.com/ZQM-Computing/dlt-cookbook) — ELT pipelines from Python into Postgres and DuckDB
- [nifi-cookbook](https://github.com/ZQM-Computing/nifi-cookbook) — Visual dataflow and ingestion pipelines
- [dbt-cookbook](https://github.com/ZQM-Computing/dbt-cookbook) — SQL transformations and tests on warehouse tables

## Additional validation notes

The `dlt-example.yml` workflow installs pinned test dependencies on the self-hosted Linux runner, records exact runtime versions, and runs pytest against the synthetic Prefect + dlt + DuckDB flow. The assertions verify destination row count, distinct IDs, expected ID range, and repeat-run replace behavior. They do not validate worker deployment, a Prefect server, Postgres destinations, remote storage, schedule persistence, or production fleet execution. Patterns 01–03 remain design-only.

## Coordinate reference systems and spatial semantics

The implemented pattern loads synthetic tabular records and does not perform spatial processing. No repository-wide CRS, coordinate order, or measurement units are established. Future geospatial flows must declare source and destination CRS, axis order, horizontal/vertical units, reprojection method, and nodata/geometry semantics where relevant; do not treat orchestration success as validation of spatial transformations.

## Data provenance and licensing

Pattern 04 uses a 20-row synthetic source and local DuckDB destination. The 20-row result is this example's fixture and is distinct from historical fleet dlt demo row counts recorded in the pattern README. Do not treat it as real source data. Future flows should retain source/provider, retrieval time, license, schema version, and transformation lineage. Repository code is MIT-licensed; Prefect, dlt, DuckDB, adapters, and external data retain their own terms.

## Performance and operational limits

The passing test covers a small local fixture, not throughput, scheduling reliability, worker concurrency, retry storms, backfills, remote destinations, or large geospatial payloads. The local DuckDB contract does not establish production capacity or durability. Measure flow latency, task retries, resource use, destination load, and recovery behavior with representative workloads before deployment.

## Security

Treat flow code, deployment parameters, environment variables, and source data as untrusted inputs. Keep API keys and database credentials in a secret manager or protected runtime environment, not flow code or committed profiles. Apply least-privilege destination roles and restrict Prefect API/server access. Review logs and task artifacts for sensitive source records and credential leakage. CI uses synthetic data and does not validate production secrets, network boundaries, or authorization.

## Relationships

- **Pipeline integration:** [dlt cookbook](https://github.com/ZQM-Computing/dlt-cookbook) documents the pipeline library used by pattern 04; the tested combination is local DuckDB only.
- **Destination layer:** [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) and [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) cover analytical destinations; Postgres is not validated by this repository's pattern 04.
- **Ingestion alternatives:** [NiFi cookbook](https://github.com/ZQM-Computing/nifi-cookbook) documents visual dataflow patterns; it is a separate toolchain.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Maintenance

Maintained independently by ZQM Computing. The verified pattern-04 test stack is Python 3.11.17, Prefect 3.9.0, dlt 1.31.0, and DuckDB 2.0.0. Dependencies are pinned in `requirements-test.txt`; rerun the exact runtime contract before changing pins. Fleet Prefect server/worker and Postgres behavior remain outside the verified scope.

## License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.

## Additional validation notes

The `dlt-example.yml` workflow installs pinned test dependencies on the self-hosted Linux runner, records exact runtime versions, and runs pytest against the synthetic Prefect + dlt + DuckDB flow. The assertions verify destination row count, distinct IDs, expected ID range, and repeat-run replace behavior. They do not validate worker deployment, a Prefect server, Postgres destinations, remote storage, schedule persistence, or production fleet execution. Patterns 01–03 remain design-only.

## Additional coordinate-semantics notes

The implemented pattern loads synthetic tabular records and does not perform spatial processing. No repository-wide CRS, coordinate order, or measurement units are established. Future geospatial flows must declare source and destination CRS, axis order, horizontal/vertical units, reprojection method, and nodata/geometry semantics where relevant; do not treat orchestration success as validation of spatial transformations.

## Additional provenance and licensing notes

Pattern 04 uses a 20-row synthetic source and local DuckDB destination. The 20-row result is this example's fixture and is distinct from historical fleet dlt demo row counts recorded in the pattern README. Do not treat it as real source data. Future flows should retain source/provider, retrieval time, license, schema version, and transformation lineage. Repository code is MIT-licensed; Prefect, dlt, DuckDB, adapters, and external data retain their own terms.

## Additional performance limits

The passing test covers a small local fixture, not throughput, scheduling reliability, worker concurrency, retry storms, backfills, remote destinations, or large geospatial payloads. The local DuckDB contract does not establish production capacity or durability. Measure flow latency, task retries, resource use, destination load, and recovery behavior with representative workloads before deployment.

## Additional security notes

Treat flow code, deployment parameters, environment variables, and source data as untrusted inputs. Keep API keys and database credentials in a secret manager or protected runtime environment, not flow code or committed profiles. Apply least-privilege destination roles and restrict Prefect API/server access. Review logs and task artifacts for sensitive source records and credential leakage. CI uses synthetic data and does not validate production secrets, network boundaries, or authorization.

## Additional repository relationships

- **Pipeline integration:** [dlt cookbook](https://github.com/ZQM-Computing/dlt-cookbook) documents the pipeline library used by pattern 04; the tested combination is local DuckDB only.
- **Destination layer:** [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) and [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) cover analytical destinations; Postgres is not validated by this repository's pattern 04.
- **Ingestion alternatives:** [NiFi cookbook](https://github.com/ZQM-Computing/nifi-cookbook) documents visual dataflow patterns; it is a separate toolchain.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Additional maintenance notes

Maintained independently by ZQM Computing. The verified pattern-04 test stack is Python 3.11.17, Prefect 3.9.0, dlt 1.31.0, and DuckDB 2.0.0. Dependencies are pinned in `requirements-test.txt`; rerun the exact runtime contract before changing pins. Fleet Prefect server/worker and Postgres behavior remain outside the verified scope.

## Additional license notes

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
