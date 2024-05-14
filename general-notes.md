- Oracle comes with the following default tablespaces: `SYSTEM`, `SYSAUX`, `USERS`, `UNDOTBS1`, `DATA` and `TEMP`.
- You cannot rename a user/schema.
- Static Data Dictionary Views
  - https://www.oreilly.com/library/view/oracle-database-administration/1565925165/ch14s01.html
  - since Oracle 6
  - These are views owned by `SYS`
# health check
`lsnrctl status`
- `pg_isready` is more granular, allowing you to check the status of a specific PostgreSQL database.
- In Oracle, the listener status reflects the availability of all databases served by that listener. Or fallback to using another client (dev required)

# ILM
https://github.com/davidkhala/oracle-database-collection/wiki/archive-solutions
To implement an Information Lifecycle Management (ILM) strategy for data movement in your database, you can use Heat Map and Automatic Data Optimization (ADO) features.
## Heat Map
track data access and modification.

Heat map tracking data is viewed with V$*, ALL*, DBA*, and USER* heat map views.





## Automatic Data Optimization (ADO)
You can also use **Automatic Data Optimization (ADO)** to automate the compression and movement of data between different tiers of storage within the database. 

The `DBMS_ILM` package supports immediate evaluation or execution of ADO related tasks. 

ADO task states: `Inactive`, `Active`, `Completed`

Relation with Heat Map
- The HEAT_MAP initialization parameter also enables and disables Automatic Data Optimization (ADO).
- For ADO, Heat Map must be enabled at the system level.