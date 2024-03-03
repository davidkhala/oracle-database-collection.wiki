- Oracle comes with the following default tablespaces: `SYSTEM`, `SYSAUX`, `USERS`, `UNDOTBS1`, `DATA` and `TEMP`.
- You cannot rename a user/schema.

# health check
`lsnrctl status`
- `pg_isready` is more granular, allowing you to check the status of a specific PostgreSQL database.
- In Oracle, the listener status reflects the availability of all databases served by that listener. Or fallback to using another client (dev required)
