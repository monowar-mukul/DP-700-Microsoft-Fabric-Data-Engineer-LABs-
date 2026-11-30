# Monitor Fabric Activity

![Monitor Fabric Activity](/images/18-monitor-hub.png)

## Topic definition

The Fabric Monitoring hub is a built-in operational interface that shows activity status, run history, details, filters, and customizable columns for Fabric items the user is permitted to view.

## What this lab covered

- Created a lakehouse and Dataflow Gen2 `Get Product Data`.
- Imported public `products.csv` with anonymous authentication.
- Published the dataflow to lakehouse table `products`.
- Created notebook `Query Products`, attached the lakehouse, ran Spark, and stopped the session.
- Monitored dataflow and notebook activity through the Monitoring hub.
- Reviewed historical runs, details, filters, and column options.

## Architecture and implementation summary

The lab demonstrates the end-to-end Fabric workflow shown in the architecture image above. Resource names and settings are preserved where the source specified them; items described as user chosen remain intentionally unnamed.

## Key considerations

- Monitoring hub observes activity metadata; it is not a business-data destination.
- The source inconsistently uses `products` and `Products`; verify actual case.

## Source lab

`18-monitor-hub.md` or the corresponding Microsoft Learn lab file used for this documentation set.
