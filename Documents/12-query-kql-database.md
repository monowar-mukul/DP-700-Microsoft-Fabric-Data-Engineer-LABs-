# Query Data in a Microsoft Fabric Eventhouse

![Query Data in a Microsoft Fabric Eventhouse](/images/12-query-kql-database.png)

## Topic definition

An Eventhouse stores real-time analytical data in KQL databases. KQL querysets support fast exploration, projection, filtering, sorting, and aggregation; a limited read-only T-SQL interface can access the same database.

## What this lab covered

- Created the Real-Time Intelligence sample `RTISample`.
- Used Eventhouse `RTISample`, KQL database `RTISample`, and table `Bikestream`.
- Explored rows with `take` and selected columns with `project`.
- Summed `No_Bikes` by `Neighbourhood`.
- Handled missing neighbourhood labels and filtered for `Chelsea`.
- Explored the read-only T-SQL interface.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The introduction mentions taxi rides, while the actual procedure uses bicycle data.
- The excerpt ends during the first T-SQL example.

## Source lab

`12-query-kql-database.md` or the corresponding Microsoft Learn lab file used for this documentation set.
