# Load a Fabric Warehouse Using T-SQL

![Load a Fabric Warehouse Using T-SQL](/images/06a-data-warehouse-load.png)

## Topic definition

A common warehouse loading pattern stages source data in a lakehouse, exposes it through the lakehouse SQL analytics endpoint, and uses cross-database T-SQL to load warehouse dimensions and facts.

## What this lab covered

- Uploaded `sales.csv` to a lakehouse and loaded `dbo.staging_sales`.
- Used the automatic lakehouse SQL analytics endpoint for read access.
- Created warehouse schema `Sales`.
- Created `Sales.Dim_Customer`, `Sales.Dim_Item`, and `Sales.Fact_Sales`.
- Created view `Sales.Staging_Sales` over the lakehouse staging table.
- Defined visible portions of `Sales.LoadDataFromStaging(@OrderYear INT)` for dimension loading.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Dimension primary keys are `NOT ENFORCED`.
- The available excerpt ends before fact-loading SQL and procedure execution.

## Source lab

`06a-data-warehouse-load.md` or the corresponding Microsoft Learn lab file used for this documentation set.
