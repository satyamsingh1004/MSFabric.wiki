* In Microsoft Fabric, each workspace is assigned a Spark cluster. An administrator can manage settings for the Spark cluster in the Data Engineering/Science section of the workspace settings.
* In order to set additional default libraries or persist library specifications for code items, you need workspace admin permissions to create an environment and set the default environment for the workspace.
* To edit and run Spark code in Microsoft Fabric, you can use notebooks, or you can define a Spark job.
* If you want to use Spark to ingest and transform data as part of an automated process, you can define a Spark job to run a script on-demand or based on a schedule.
* To configure a Spark job, create a Spark Job Definition in your workspace and specify the script it should run. 
* Specifying an explicit schema also improves performance!
* You can partition the data by multiple columns, which results in a hierarchy of folders for each partitioning key. For example, you might partition sales order data by year and month, so that the folder hierarchy includes a folder for each year value, which in turn contains a subfolder for each month value.
* road_bikes_df = spark.read.parquet('Files/bike_data/Category=Road Bikes')
* The partitioning columns specified in the file path are omitted in the resulting dataframe. The results produced by the example query would not include a Category column
* The Spark catalog is a metastore for relational data objects such as views and tables. 
* In Microsoft Fabric, data for managed tables is stored in the Tables storage location shown in your data lake, and any tables created using Spark are listed there.
* The Spark catalog supports tables based on files in various formats. The preferred format in Microsoft Fabric is delta
* You can create tables based on multiple file formats (including CSV, Parquet, Avro, and others) but delta lake is a Spark technology that adds relational database capabilities to tables;including support for transactions, row versioning, and other useful features.
* Delta Lake is an open-source storage layer that adds relational database semantics to Spark-based data lake processing.
*  atomicity (transactions complete as a single unit of work), consistency (transactions leave the database in a consistent state), isolation (in-process transactions can't interfere with one another), and durability (when a transaction completes, the changes it made are persisted).
*When using a delta table as a streaming source, only append operations can be included in the stream. Data modifications will cause an error unless you specify the ignoreChanges or ignoreDeletes option.
* The files for managed table are stored in the Tables folder in the OneLake storage for the lakehouse. 
