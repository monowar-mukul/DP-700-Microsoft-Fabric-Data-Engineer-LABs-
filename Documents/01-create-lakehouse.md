# Create a Microsoft Fabric Lakehouse

![Create a Microsoft Fabric Lakehouse](/images/01-create-lakehouse.png)

## Topic definition

A Fabric lakehouse combines file storage and managed Delta tables in OneLake, with an automatically provisioned SQL analytics endpoint for relational querying.

## What this lab covered

- Created a capacity-backed Microsoft Fabric workspace and a user-named lakehouse.
- Downloaded `sales.csv`, uploaded it to `Files/data`, and previewed the file.
- Loaded the CSV into the managed Delta table `sales`.
- Reviewed the Delta representation, including Parquet files and `_delta_log`.
- Used the SQL analytics endpoint to calculate revenue by item.
- Explored the shortcut dialog without creating a shortcut.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Workspace and lakehouse names are user chosen.
- The CSV remains in Files after the managed table is created.
- Shortcuts were explored only; they were not deployed.

## Source lab

`01-create-lakehouse.md` or the corresponding Microsoft Learn lab file used for this documentation set.
