# Get Started with Real-Time Intelligence

![Get Started with Real-Time Intelligence](/images/07-real-time-intelligence.png)

## Topic definition

Real-Time Intelligence in Fabric ingests event data with Eventstream, stores it in an Eventhouse/KQL database, analyzes it with KQL, and can present results in native real-time dashboards.

## What this lab covered

- Connected the `stock` Stock market sample source.
- Created Eventstream `stock-data` and default stream `stock-data-stream`.
- Created a user-named Eventhouse and same-named KQL database.
- Connected destination `stock-table` to table `stock`.
- Queried average `bidPrice` by symbol over `ago(5m)`.
- Pinned results to `Stock Dashboard` as tile `Average Prices` using a column chart.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The source is sample data, not a claimed live financial feed.
- The five-minute interval is a KQL lookback window, not a lab duration.

## Source lab

`07-real-time-intelligence.md` or the corresponding Microsoft Learn lab file used for this documentation set.
