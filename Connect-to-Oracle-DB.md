# Oracle Net: manage db session
It establishs and maintaining the connection between the client application and database server,
- formerly known as "SQL*Net" or "Net8"

## Instant Client
- Basic Light vs Basic
  - Basic Light has smaller in size, contains only English language error message files and only a few supported character set definitions (~250 sets)
  
### Windows OS as client
- If you do not have Oracle Database on this computer, then install the [Instant Client Basic or Basic Light package](https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html)
- A Microsoft Visual Studio Redistributable suitable for your Oracle client library version must be available.
  - The 21.6 Basic Light package requires the [Microsoft Visual Studio 2017 Redistributable](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).

## SQLPlus

## SQLDeveloper

## PDB

# Kafka Application
Oracle Database 19c introduces Kafka application compatibility, powered by TEQ 

## [Configuring Transactional Event Queues (TEQ) in Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/21/adque/Kafka_cient_interface_TEQ.html#GUID-450E3352-08B7-4471-AA87-168B47782078)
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