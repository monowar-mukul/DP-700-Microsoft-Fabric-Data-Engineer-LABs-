# Analyze Data in a Fabric Warehouse

![Analyze Data in a Fabric Warehouse](/images/06-data-warehouse.png)

## Topic definition

A Fabric Warehouse provides a relational analytics engine in OneLake with a T-SQL surface. Star schemas separate dimensions from facts and support efficient business aggregations.

## What this lab covered

- Created a capacity-backed workspace and a user-named Warehouse.
- Created `dbo.DimProduct` and inserted three example products.
- Copied and ran `create-dw.txt` to build the wider star schema.
- Worked with `DimProduct`, `DimCustomer`, `DimDate`, and `FactSalesOrder`.
- Defined active many-to-one, single-direction model relationships.
- Aggregated `SalesTotal` by year, month, and country/region.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Model relationships are semantic-model relationships, not SQL-enforced foreign keys.
- The `queryinsights` schema is automatic and outside the lab scope.

## Source lab

`06-data-warehouse.md` or the corresponding Microsoft Learn lab file used for this documentation set.
