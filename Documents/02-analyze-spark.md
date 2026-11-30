# Analyze Data with Apache Spark in Microsoft Fabric

![Analyze Data with Apache Spark in Microsoft Fabric](/images/02-analyze-spark.png)

## Topic definition

Apache Spark in Fabric provides managed distributed compute for notebooks. PySpark DataFrames can read files from a lakehouse, apply explicit schemas, and support interactive exploration without first persisting a table.

## What this lab covered

- Created a Fabric workspace and lakehouse.
- Downloaded and extracted `orders.zip`, then uploaded `2019.csv`, `2020.csv`, and `2021.csv` to `Files/orders/`.
- Created and attached a Fabric notebook to the lakehouse.
- Read CSV data with PySpark and corrected the header setting to `false`.
- Defined `orderSchema` with explicit string, integer, date, and float types.
- Loaded `Files/orders/*` into DataFrame `df` and displayed the results.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Spark compute is Fabric-managed, not a separately deployed cluster.
- The DataFrame is in memory and is not automatically a persisted Delta table.

## Source lab

`02-analyze-spark.md` or the corresponding Microsoft Learn lab file used for this documentation set.
