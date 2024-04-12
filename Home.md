* Microsoft Fabric is an **end-to-end analytics platform** that provides a **single, integrated environment** for data professionals and the business to collaborate on data projects.
* Fabric provides a set of integrated services that enable you to ingest, store, process, and analyze data in a single environment.
* Fabric is a unified software-as-a-service (SaaS) offering, with all your data stored in a single open format in OneLake. OneCopy is a key component of OneLake that allows you to read data from a single copy, without moving or duplicating data. OneLake combines storage locations across different regions and clouds into a single logical lake, without moving or duplicating data. OneLake is built on top of Azure Data Lake Storage (ADLS) and data can be stored in any format, including Delta, Parquet, CSV, JSON, and more.
* One important feature of OneLake is the ability to create shortcuts, which are embedded references within OneLake that point to other files or storage locations. Shortcuts allow you to quickly source your existing cloud data without having to copy it
* Fabric administration is centralized in the admin center. In the admin center you can manage groups and permissions, configure data sources and gateways, and monitor usage and performance.
* Your Fabric tenant is natively integrated with Microsoft Purview Information Protection. Fabric uses Microsoft Purview Information Protection’s sensitivity labels to help your organization classify and protect sensitive data, from ingestion to export.
* Microsoft Fabric must be enabled for your organization. The permissions required to enable Fabric are either:
  * Fabric admin
  * Power Platform admin
  * Microsoft 365 admin
* Fabric can be enabled at the tenant level or capacity level, meaning that it can be enabled for the entire organization or for specific groups of users.
* All Fabric items (lakehouses, notebooks, pipelines, etc.) are stored in OneLake and accessed via Fabric workspaces. Workspaces must be in Premium capacity to use Fabric. 
* Lakehouse (delta lake) = data lake + data warehouse
* Lakehouse data is organized in a schema-on-read format, which means you define the schema as needed rather than having a predefined schema.
* You create and configure a new lakehouse in the Data Engineering workload. Each L produces three named items in the Fabric-enabled workspace:
  * Lakehouse is the lakehouse storage and metadata, where you interact with files, folders, and table data.
  * Semantic model (default) is an automatically created data model based on the tables in the lakehouse. Power BI reports can be built from the semantic model.
  * SQL Endpoint is a read-only SQL endpoint through which you can connect and query data with Transact-SQL.
