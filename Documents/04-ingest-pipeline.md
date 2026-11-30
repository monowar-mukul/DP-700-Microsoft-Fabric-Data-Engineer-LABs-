# Ingest Data with a Fabric Pipeline

![Ingest Data with a Fabric Pipeline](/images/04-ingest-pipeline.png)

## Topic definition

A Fabric data pipeline orchestrates data movement. In this lab, an HTTP Copy Data activity ingests a public CSV into OneLake, after which a PySpark notebook transforms the data and appends it to a Delta table.

## What this lab covered

- Created a lakehouse and the `Files/new_data` folder.
- Created pipeline `Ingest Sales Data`.
- Configured an anonymous HTTP GET source for `sales.csv`.
- Copied the file to `Files/new_data/sales.csv` as delimited text.
- Created a PySpark notebook with parameter `table_name = "sales"`.
- Transformed order and customer columns and appended to Delta table `sales`.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The notebook run shown in the source is manual.
- Repeated append runs can create duplicate rows.

## Source lab

`04-ingest-pipeline.md` or the corresponding Microsoft Learn lab file used for this documentation set.
