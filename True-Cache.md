- Released in 23ai (backport technology from ExaData)
- https://docs.oracle.com/en/database/oracle/oracle-database/23/odbtc/overview-oracle-true-cache.html#ODBTC-GUID-147CD53B-DEA7-438C-9639-EDC18DAB114B

# Design notes
- A True Cache instance satisfies queries by using data that it caches for the database application services that it handles.
  - When a cache miss occurs, a True Cache instance fetches blocks from the primary database instance.
  - When a True Cache instance first starts, in addition to fetching blocks during cache miss, it also fetches surrounding blocks in large chunks to warm up.
- Redo log based: similar to how a real-time redo apply happens in an Oracle Data Guard configuration
  - **sub-second lag**: After a block is cached, it's updated automatically through redo apply from a primary database, usually with a sub-second lag.
  - The primary database redo blocks are continuously sent to the True Cache standby redo log files by the LGWR process on the primary database instance in ASYNC mode.

- **Native strong consistency**: Each query to a True Cache instance always returns consistent data and only committed data.
## [Application Model](https://docs.oracle.com/en/database/oracle/oracle-database/23/odbtc/application-usage-models.html#GUID-516B11EB-A48F-4682-A203-B80BED778CC7)
- An application directs queries to True Cache
  - manually, for non java app: [The applications need to maintain two data sources, one to the primary database and the other to the True Cache instance. ](https://docs.oracle.com/en/database/oracle/oracle-database/23/jjdbc/JDBC-getting-started.html#GUID-DE0056E3-4E34-4F60-83CC-CE7CD531B3F0)
  - semi-automatically via the Oracle JDBC diver. The application maintains one logical connection that uses the database application service for the primary database. The JDBC Thin driver maintains physical connections to the primary database and True Cache.
    - If it's read-only, the query is sent to True Cache 




## Compare to Oracle Active Data Guard
- Glenn: It is actually use the active data guard redirect to a cache layer

Similar  
- True Cache is a fully functional, read-only replication of the primary database

Different
- True Cache is mostly diskless.

# license
- You can use True Cache with DBEE and [DB free edition](https://github.com/oracle/docker-images/blob/main/OracleDatabase/SingleInstance/README.md#running-oracle-true-cache-in-a-container-supported-from-version-2340-onwards)
- You cannot use True Cache in DBSE

# Drawback
- Memory consuming
- True Cache is a read-only cache, so you can't directly update the cache, but you can use [DML redirection](https://docs.oracle.com/en/database/oracle/oracle-database/23/odbtc/enabling-dml-redirection.html#GUID-FC9A3203-B55B-4BC2-879D-A7DF2CAD3B2B) to indirectly update the cache.

# Ref
https://blogs.oracle.com/database/post/introducing-oracle-true-cache