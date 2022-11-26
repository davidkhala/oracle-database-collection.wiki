
- PL/SQL can also directly be called from the command-line SQL*Plus interface.
- Direct call can also be made from external programming language calls to database.
- PL/SQL's general syntax is based on that of ADA and Pascal programming language.
- Apart from Oracle, PL/SQL is available in TimesTen in-memory database and IBM DB2.
- It offers extensive error checking, numerous data types
- It supports object-oriented programming, structured programming through functions, procedures and a variety of programming structures.

# Virtual Private Database policy
- Target: database table, view, or synonym
- Command: `DBMS_RLS`
- Policy Function: define the `WHERE` filter of RLS



## TroubleShoot
- `show ...` trigger `ORA-00900: invalid SQL statement` because it is a SQL*Plus command