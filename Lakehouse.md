* Lakehouse (delta lake) = data lake + data warehouse
* Lakehouse data is organized in a schema-on-read format, which means you define the schema as needed rather than having a predefined schema.
* You create and configure a new lakehouse in the Data Engineering workload. Each L produces three named items in the Fabric-enabled workspace:
  * Lakehouse is the lakehouse storage and metadata, where you interact with files, folders, and table data.
  * Semantic model (default) is an automatically created data model based on the tables in the lakehouse. Power BI reports can be built from the semantic model.
  * SQL Endpoint is a read-only SQL endpoint through which you can connect and query data with Transact-SQL.