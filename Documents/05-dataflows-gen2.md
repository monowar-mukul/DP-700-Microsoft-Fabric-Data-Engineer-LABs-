# Create and Use Dataflows Gen2

![Create and Use Dataflows Gen2](/images/05-dataflows-gen2.png)

## Topic definition

Dataflow Gen2 is Fabric’s low-code Power Query ingestion and transformation experience. It can connect to sources, apply transformations, and load data into Fabric destinations such as lakehouse Delta tables.

## What this lab covered

- Created a workspace and lakehouse.
- Connected Dataflow Gen2 directly to the public `orders.csv` URL with anonymous authentication and no gateway.
- Converted `OrderDate` to Date and added `MonthNo = Date.Month([OrderDate])`.
- Configured destination table `orders`.
- Disabled automatic destination settings and selected Append.
- Published `Dataflow 1` and ran it from pipeline `Load data` through activity `Dataflow1`.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The source uses anonymous authentication; the lakehouse destination uses organizational credentials.
- Repeated append loads can duplicate rows.
- No schedule was configured.

## Source lab

`05-dataflows-gen2.md` or the corresponding Microsoft Learn lab file used for this documentation set.
