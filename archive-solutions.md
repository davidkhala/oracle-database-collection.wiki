https://aws.amazon.com/blogs/database/part-2-archival-solutions-for-oracle-database-workloads-in-aws/
# Oracle Data Pump Access Driver
- target location: file system
- Physical dump (proprietary Format)
- Must use Oracle external tables to access data within files
# [Oracle In-Database Archiving (IDA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/control-validity-visibility-data.html#GUID-BD1D524E-A55F-4CD4-911E-092E596F0D80) 
- Free feature: not required DB option license. It is also included in Oracle SE2
- target location: same Oracle table
- Logical dump
- Aggregating current and archival data requires setting the Oracle initialization parameter `ROW ARCHIVAL VISIBILITY` to `ALL`.
- SQL must be submitted to move current data to archive data.

# [Information lifecycle management (ILM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/manage-data-db-ilm.html#GUID-69D6BDC0-3F05-49AF-81C8-51E83FA0B4A0)
- allows you to define data classes and place them on different storage tiers
- Oracle ILM cannot be fully implemented with Amazon RDS
- Physical dump
- target location: different table in same/different DB
- Data will be migrated from a partitioned source table to a partitioned archive table.
## aggregation
```
CREATE VIEW all_data AS
SELECT *
FROM PDB1.table_name
UNION ALL
SELECT *
FROM PDB2.table_name;
```
