# Use Delta Tables in Apache Spark

![Use Delta Tables in Apache Spark](/images/03-delta-lake.png)

## Topic definition

Delta Lake is an open table format that combines Parquet data files with a transaction log. In Fabric, Spark can create managed tables or register external tables whose files remain at a specified OneLake path.

## What this lab covered

- Uploaded `products.csv` to the lakehouse and read it into a typed DataFrame.
- Created managed Delta table `managed_products` with `saveAsTable`.
- Created external Delta table `external_products` with data under `Files/external_products`.
- Compared managed and external table storage behavior.
- Inspected table metadata with `DESCRIBE FORMATTED managed_products`.
- Reviewed table files and `_delta_log`.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- The external table data remains in the same OneLake lakehouse in this lab.
- The ABFS placeholder must be replaced with the copied Files path.

## Source lab

`03-delta-lake.md` or the corresponding Microsoft Learn lab file used for this documentation set.
