https://aws.amazon.com/blogs/database/part-2-archival-solutions-for-oracle-database-workloads-in-aws/
# Oracle Data Pump Access Driver
- target location: file system
- Physical dump (proprietary Format)
- Must use Oracle external tables to access data within files
# [Oracle In-Database Archiving (IDA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/control-validity-visibility-data.html#GUID-BD1D524E-A55F-4CD4-911E-092E596F0D80) 
[blog](https://blogs.oracle.com/dbstorage/post/in-database-archiving-a-little-known-oracle-database-feature)
- Free feature: not required DB option license. It is also included in Oracle SE2
- target location: same Oracle table
- Logical dump
- Aggregating current and archival data requires setting the Oracle initialization parameter `ROW ARCHIVAL VISIBILITY` to `ALL`.
- SQL must be submitted to move current data to archive data.

# Transportable
When you use transportable tablespaces or transportable tables, the transported data is a self-contained set of files that can be imported into any Oracle database.
## Compare to Data Pump
The Transportable Tablespace method is generally much faster than a conventional export/import of the same data 
- because the data files containing all of the actual data are simply copied to the destination location. 
- You use Data Pump to transfer only the metadata of the tablespace objects to the new database.

# [Information lifecycle management (ILM)](https://docs.oracle.com/en/database/oracle/oracle-database/23/vldbg/time-based-info.html#GUID-AC2B567F-14EF-4E7A-9992-076A2A820305)

To implement an Information Lifecycle Management (ILM) strategy for data movement in your database, you can use Heat Map and Automatic Data Optimization (ADO) features.

- License (DB option) requirement
  - [Advance Compression](https://github.com/davidkhala/oracle-database-collection/tree/main/licenses#advanced-compression)
    - For feature: Automatic Data Optimization
  - [Partitioning](https://github.com/davidkhala/oracle-database-collection/blob/main/licenses/README.md#partitioning) DBO
- allows you to define data classes and place them on different storage tiers

[Details](https://github.com/davidkhala/oracle-database-collection/tree/main/ILM)



## Heat Map
track data access and modification.

## Automatic Data Optimization (ADO)
You can also use **ADO** to automate the compression and movement of data between different tiers of storage within the database. 

# Build your own
https://stackoverflow.com/questions/1717932/whats-the-best-way-to-perform-data-archiving-on-an-oracle-database

