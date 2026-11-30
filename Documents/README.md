# Microsoft Fabric Lab Documentation

This folder contains one GitHub-ready Markdown summary per lab, plus the architecture infographic generated for that lab.

## Labs

- [Create a Microsoft Fabric Lakehouse](01-create-lakehouse.md)
- [Analyze Data with Apache Spark in Microsoft Fabric](02-analyze-spark.md)
- [Use Delta Tables in Apache Spark](03-delta-lake.md)
- [Implement a Medallion Lakehouse Architecture](03b-medallion-lakehouse.md)
- [Ingest Data with a Fabric Pipeline](04-ingest-pipeline.md)
- [Create and Use Dataflows Gen2](05-dataflows-gen2.md)
- [Analyze Data in a Fabric Warehouse](06-data-warehouse.md)
- [Load a Fabric Warehouse Using T-SQL](06a-data-warehouse-load.md)
- [Secure a Microsoft Fabric Data Warehouse](06d-secure-data-warehouse.md)
- [Get Started with Real-Time Intelligence](07-real-time-intelligence.md)
- [Ingest Real-Time Data with Eventstream](09-real-time-analytics-eventstream.md)
- [Query Data in a Microsoft Fabric Eventhouse](12-query-kql-database.md)
- [Monitor Fabric Activity](18-monitor-hub.md)
- [Secure Data Access in Microsoft Fabric](19-secure-data-access.md)
- [Implement Deployment Pipelines in Microsoft Fabric](21-implement-cicd.md)

## Repository structure

```text
Documentation/
  README.md
  <lab>.md
  images/
    <lab>.png
```

All image links use relative paths and will render when the `Documentation` folder is committed to GitHub without changing its internal structure.
