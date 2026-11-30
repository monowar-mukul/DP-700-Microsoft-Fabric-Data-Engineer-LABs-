# Secure a Microsoft Fabric Data Warehouse

![Secure a Microsoft Fabric Data Warehouse](/images/06d-secure-data-warehouse.png)

## Topic definition

Fabric Warehouse security can combine workspace roles, SQL permissions, dynamic data masking, and row-level security. Dynamic masking changes query output for unauthorized users but does not encrypt stored data.

## What this lab covered

- Used separate Workspace Admin and Workspace Viewer test identities.
- Created `dbo.Customers` with partial, default, and email masks.
- Compared masked Viewer results with unmasked Admin results.
- Granted `UNMASK` on `dbo.Customers` to the test user.
- Created `dbo.Sales` with six example orders and schema `rls`.
- Prepared the row-level security exercise.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Masking is not encryption and does not replace access controls.
- The RLS predicate/policy and column-level security implementation were not visible in the supplied excerpt.

## Source lab

`06d-secure-data-warehouse.md` or the corresponding Microsoft Learn lab file used for this documentation set.
