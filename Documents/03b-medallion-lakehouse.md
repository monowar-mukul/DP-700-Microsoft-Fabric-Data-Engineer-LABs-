# Implement a Medallion Lakehouse Architecture

![Implement a Medallion Lakehouse Architecture](/images/03b-medallion-lakehouse.png)

## Topic definition

The medallion pattern organizes data into Bronze, Silver, and Gold layers. Bronze preserves raw data, Silver improves quality and structure, and Gold is shaped for analytics and semantic models.

## What this lab covered

- Created the `Sales` lakehouse in a Fabric workspace.
- Uploaded `2019.csv`, `2020.csv`, and `2021.csv` to `Files/bronze/`.
- Created notebook `Transform data for Silver`.
- Read `Files/bronze/*.csv` with an explicit schema.
- Added filename, flag, and audit timestamp columns.
- Replaced missing `CustomerName` values with `Unknown`.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The available lab excerpt ends during Silver preparation.
- Silver writes, Gold table names, and semantic-model relationships were stated objectives but were not verified in the excerpt.

## Source lab

`03b-medallion-lakehouse.md` or the corresponding Microsoft Learn lab file used for this documentation set.
