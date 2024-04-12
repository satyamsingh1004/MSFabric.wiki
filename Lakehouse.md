* Lakehouse (delta lake) = data lake + data warehouse
* Lakehouse data is organized in a schema-on-read format, which means you define the schema as needed rather than having a predefined schema.
* You create and configure a new lakehouse in the Data Engineering workload. Each L produces three named items in the Fabric-enabled workspace:
  * Lakehouse is the lakehouse storage and metadata, where you interact with files, folders, and table data.
  * Semantic model (default) is an automatically created data model based on the tables in the lakehouse. Power BI reports can be built from the semantic model.
  * SQL Endpoint is a read-only SQL endpoint through which you can connect and query data with Transact-SQL.
* Shortcuts enable you to integrate data into your lakehouse while keeping it stored in external storage ( a different storage account or even a different cloud provider). The user must have permissions in the target location to read the data.
* Fabric lakehouse permissions are granted either at the workspace or item level. 
* The data in your lakehouse tables is included in a semantic model that defines a relational model for your data. You can edit this semantic model (or create other semantic models), defining custom measures, hierarchies, aggregations, and other elements of a semantic model. You can then use the semantic model as the source for a Power BI report that enables you to visualize and analyze the data.
* 

