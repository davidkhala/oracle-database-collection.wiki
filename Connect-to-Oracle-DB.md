# Oracle Net: manage db session
It establishs and maintaining the connection between the client application and database server,
- formerly known as "SQL*Net" or "Net8"

## [Instant Client](https://www.oracle.com/database/technologies/instant-client.html)
aka. thick client mode
- adopt Oracle 原生加密(NNE) instead of TLS
### Components
Base - one of these packages is required
- Basic Package
- Basic Light Package: Basic Light has smaller in size, contains only English language error message files and only a few supported character set definitions (~250 sets)

Tools: optional packages
- [SQL*Plus Package]
- [Tools Package]: Includes Data Pump, SQL*Loader and Workload Replay Client

Development and Runtime - optional packages
- SDK Package
- JDBC Supplement Package
- ODBC Package
- Precompiler Package: Additional files for Pro*C and Pro*COBOL

## SQLPlus

## SQLDeveloper
SQL Developer ships with all Oracle Database (on-prem) installs.
## SQLcl
[SQLcl is a command-line interface for Oracle Database that combines the power of SQL*Plus and SQL Developer](https://www.oracle.com/database/technologies/appdev/sqlcl/sqlcl-faq.html)
- Remember that SQLcl IS SQL Developer, just with a CLI vs a GUI.
- SQLcl is included with SQL Developer


# Kafka Application
Kafka application compatibility, powered by TEQ
- introduced in 19c
- mature in 23ai

## [Configuring Transactional Event Queues (TEQ) in Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/23/adque/Kafka_cient_interface_TEQ.html#GUID-6E031525-8D92-4862-AF11-F433184EF4B6)
- Create a database user.
- Grant the following user privileges.
    - `grant connect, resource to user.`
    - `grant execute on dbms_aq to user.`
    - `grant execute on dbms_aqadm to user.`
    - `grant execute on dbms_aqin to user.`
    - `grant execute on dbms_aqjms to user.`
    - `grant select_catalog_role to user.`
- Set the correct database configuration parameter to use TEQ.
    - `set streams_pool_size=400M`
- Set LOCAL_LISTENER database parameter
    - set LOCAL_LISTENER= (ADDRESS=(PROTOCOL=TCP)(HOST=<HOST NAME/ IP> )(PORT=<PORT NUMBER>))


## Notes
- [ConnectionString for PDB](https://docs.oracle.com/en-us/iaas/Content/Database/Tasks/connectingDB.htm#ariaid-title6)