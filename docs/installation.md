# Installation and runtime prerequisites

## Validated local runtime path

The repository's current runtime-tested path is pattern 04: a synthetic dlt flow into a local DuckDB file. It is not a Prefect server/worker deployment test and does not validate Postgres or production scheduling.

Requirements recorded by the exact-head CI evidence:
- Python 3.11.17
- Prefect 3.9.0
- dlt 1.31.0
- DuckDB 2.0.0

Create an isolated environment and install the repository's pinned test/runtime contract:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-test.txt
python -m pytest -q
python examples/04-dlt-flow/dlt_flow.py
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-test.txt
python -m pytest -q
python examples/04-dlt-flow/dlt_flow.py
```

Expected: local synthetic DuckDB table contains 20 rows and 20 distinct IDs; repeat-run behavior is checked by the test contract. The flow writes a local database artifact. Remove only that generated artifact after confirming its identity.

## Optional Prefect server/worker

Patterns 01–03 remain design-only. A Prefect server, worker/work pool, scheduler, persistent database, and deployment configuration are separate runtime prerequisites. Do not infer those from the local Python package install. Add version-pinned service definitions and disposable API/worker tests before claiming deployment support.

**Status: local Python/DuckDB runtime path has exact pins and reported CI evidence; orchestration service deployment remains unverified.**


## CI execution boundary

The README's historical exact-head runtime evidence comes from a workflow configured with `runs-on: [self-hosted, Linux, X64, zqm-linux]` and a `pull_request` trigger. The estate's self-hosted runner isolation, workspace lifecycle, and public-PR trust boundary have not been independently verified. Do not dispatch this workflow or treat its historical pass as a safe, reproducible clean-machine installation until runner isolation and PR exposure are reviewed. This guide's commands describe a reproducible local candidate path; this audit did not execute them.
