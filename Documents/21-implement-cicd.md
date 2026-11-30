# Implement Deployment Pipelines in Microsoft Fabric

![Implement Deployment Pipelines in Microsoft Fabric](/images/21-implement-cicd.png)

## Topic definition

Fabric deployment pipelines promote supported item definitions across Development, Test, and Production stages. They support comparison and controlled promotion but do not copy lakehouse files or table data.

## What this lab covered

- Created workspaces `Development`, `Test`, and `Production`.
- Created a user-named deployment pipeline with default stages.
- Assigned each stage to its matching workspace.
- Created `LabLakehouse` in Development and started with sample data.
- Compared Development and Test, then deployed to Test and Production.
- Verified the lakehouse item in destination workspaces and reviewed cleanup.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Workspace Admin permissions are required.
- Green synchronization checks indicate supported item-definition parity, not data parity.
- Git integration and automatic CI triggers were not configured.

## Source lab

`21-implement-cicd.md` or the corresponding Microsoft Learn lab file used for this documentation set.
