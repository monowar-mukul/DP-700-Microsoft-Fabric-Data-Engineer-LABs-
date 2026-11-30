# Ingest Real-Time Data with Eventstream

![Ingest Real-Time Data with Eventstream](/images/09-real-time-analytics-eventstream.png)

## Topic definition

Eventstream can route the same event source through multiple branches. One branch can preserve raw events while another applies streaming transformations before writing to separate KQL tables.

## What this lab covered

- Created Eventstream `Bicycle-data` from sample source `Bicycles`.
- Published raw events through destination node `bikes-table` to table `bikes`.
- Configured shared destination settings for event processing before ingestion and JSON.
- Queried `bikes` with an ingestion-time filter for the last 24 hours.
- Created transform `GroupByStreet`.
- Configured `Sum(No_Bikes)` by `Street` in a five-second tumbling window for destination `bikes-by-street-table` and table `bikes-by-street`.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The shown KQL source does not contain a 100-row limit despite the lab wording.
- The excerpt ends before final publication of the aggregate path.

## Source lab

`09-real-time-analytics-eventstream.md` or the corresponding Microsoft Learn lab file used for this documentation set.
