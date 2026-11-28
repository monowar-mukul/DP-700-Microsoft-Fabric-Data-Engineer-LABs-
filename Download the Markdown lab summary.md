# Microsoft Fabric Lakehouse Lab Summary

## Lab Overview

This lab introduces the core **Microsoft Fabric Lakehouse workflow**, taking raw CSV data from an external source and turning it into a structured **Delta table** inside a Fabric Lakehouse. It also introduces **OneLake shortcuts** and other Fabric data-integration options without presenting those explored features as deployed resources.

## What the Lab Covers

### 1. Create a Fabric Workspace

Create the workspace **DP700Lab1** and associate the workspace with an existing **Fabric capacity**. An activated Fabric trial can serve as an alternative prerequisite.

### 2. Create a Lakehouse

Within **DP700Lab1**, create a Lakehouse also named **DP700Lab1**. The Lakehouse provides the central location for working with both file-based and table-based data.

### 3. Organize the Files Area

Under the Lakehouse **Files** section, create a **Data** subfolder. This provides an organized location for the source data used by the lab.

### 4. Upload the Source CSV

Download the supplied sales CSV from **GitHub** to the local system and then upload the file into **Files > Data** in the Lakehouse. The workflow therefore demonstrates a manual download-and-upload process rather than direct GitHub ingestion.

### 5. Create the Delta Table

Use **Load to tables** to convert the uploaded sales CSV into a Delta table named **Sales**. The import uses a **comma separator**, with the CSV header used to generate the table's column names. The resulting table is then available through the Lakehouse **Tables** area for structured analytics.

### 6. Inspect Data and Explore Integration Options

Review the **Sales** table, including its fields and data types, and explore the available shortcut functionality. The shortcut options demonstrate how Fabric can reference data in place from sources such as **OneLake**, **Azure Data Lake Storage Gen2**, and **Dataverse**, rather than requiring every dataset to be copied into the Lakehouse.

## Key Architecture Flow

```text
Fabric Capacity
      |
      v
Workspace: DP700Lab1
      |
      v
Lakehouse: DP700Lab1
      |
      +--> Files --> Data --> Sales CSV
      |                         |
      |                  Load to tables
      |                         |
      +--> Tables <--------- Sales (Delta table)
```

The external source workflow is:

```text
GitHub CSV Source --> Local System --> Files/Data --> Sales Delta Table
```

## Key Learning Outcome

The lab demonstrates the relationship between the main Fabric objects:

**Fabric Capacity -> Workspace -> Lakehouse -> Files/Data -> Sales CSV -> Delta Table (Sales)**

The practical focus is understanding how file-based data enters a **Fabric Lakehouse**, how that data is converted into a managed **Delta table**, and how **OneLake shortcuts** can support data virtualization by referencing external data without necessarily copying the underlying data.

## Important Distinction

The following components are part of the configured workflow shown in the lab material:

- **Workspace:** DP700Lab1
- **Lakehouse:** DP700Lab1
- **Data subfolder** under Files
- Uploaded **Sales CSV**
- **Sales** Delta table

The following are presented as exploration or integration options in the available material and should not be interpreted as resources created by the lab:

- **OneLake shortcuts**
- **Azure Data Lake Storage Gen2**
- **Dataverse**
- **Dataflow Gen2**
- **Pipelines**

## Summary

This lab establishes the fundamental Microsoft Fabric Lakehouse pattern of **organizing raw files, loading CSV data into Delta format, examining structured data, and exploring options for connecting additional data sources through Fabric**.

> **Note:** No estimated lab duration or completion-time information is included.
