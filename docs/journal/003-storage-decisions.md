**Date:** 2026-12-18

## Notes
I had the second meetings with the business team. We discussed the rest metrics that was skipped in previouse meeting.
I also ask for few more details, like how to mesure few metricks, what latency the data should have, etc.

I read about the storage options and for this project decided to use lake + warehouse, since we have small data volume and we need to have some access control for the data.
I wonder about the Duckdb engine for my project, because they relase the 2.0 version and now it's shared the server mode, so at first i will look at the Spike 001 to see if it's a good option, but in this case i will use the strategy -> "last responsible moment" so i will look at it after i create the lake storage and ingestion to it.
I skiped the Clickhouse option, because i used it in my previous project and i don't want to use the same engine again.

I created ADR-0001 to document the decision.

## Links
- [ADR-0001](../adr/001-storage-architecture.md)
- [Spike 001](../spikes/001-duckdb-server-as-warehouse.md)