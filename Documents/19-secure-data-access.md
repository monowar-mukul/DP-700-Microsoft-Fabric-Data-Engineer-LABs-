# Secure Data Access in Microsoft Fabric

![Secure Data Access in Microsoft Fabric](/images/19-secure-data-access.png)

## Topic definition

Fabric uses layered authorization: workspace roles govern broad workspace access, item permissions scope access to individual items, and OneLake data access roles can restrict folders inside a lakehouse.

## What this lab covered

- Created a workspace, sample warehouse, and lakehouse with sample data.
- Verified a second user initially could not see the workspace.
- Assigned Workspace Viewer and verified SQL reads of Warehouse table `Date` and lakehouse table `publicholidays`.
- Removed the Viewer role.
- Granted Warehouse item permission `ReadData` to the second user.
- Created and assigned OneLake data access role `publicholidays` to restrict the user to the matching lakehouse data.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Two test identities are required.
- Lakehouse item Read permission exposes metadata but not underlying data.
- OneLake data access roles were marked Preview in the lab source.

## Source lab

`19-secure-data-access.md` or the corresponding Microsoft Learn lab file used for this documentation set.
