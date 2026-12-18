# ADR-0001: Storage architecture – lake + warehouse

**Status:** Proposed (warehouse engine depends on Spike 001)
**Date:** 2026-12-18

## Context
- Small data volume: 15 min data from PSE (prices, generation, demand) + hourly weather, tens of thousands rows per year.
- Users: billing (Anna), market analyst (Marek, SQL + BI), management (Tomasz, monthly report).
- Billing needs to reproduce prices used in settlement up to 12 months back, even if PSE corrects data later.
- v2 will have prosumer data (PII), so we need access control.
- One person team, zero budget, everything runs locally in docker compose.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Warehouse only | simplest | no raw data history, hard to reprocess |
| Lake + warehouse | raw data kept in cheap storage, simple SQL for BI | two places with data |
| Lakehouse (Iceberg) | time travel, open format, many engines | too complex for our volume |

## Decision
Lake + warehouse:
- **Lake (S3):** bronze, raw data from sources, never changed.
- **Warehouse:** silver and gold, built with dbt.
- Warehouse engine: **Postgres or DuckDB 2.0 server – to be decided after Spike 001.**

## Consequences
- (+) Simple stack, good support in dbt, BI tools and catalogs.
- (+) Raw data in S3 lets us reprocess everything or move to lakehouse later.
- (-) Data in two places.
- (-) No time travel in warehouse → audit handled by immutable bronze + dbt snapshots (SCD2).
- (-) If data grows a lot, warehouse may need to change.

## Links
- [Spike 001](../spikes/001-duckdb-server-as-warehouse.md)