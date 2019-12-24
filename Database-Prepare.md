Preparing Oracle Database for OCI360

Enable Extended String for the pluggable database. This is required by OCI360.
More details at https://docs.oracle.com/database/121/REFRN/GUID-D424D23B-0933-425F-BC69-9C0E6724693C.htm#REFRN10321.

```
[ORACLE]$ sqlplus sys/xxx@localhost:1521/xepdb1 as sysdba
SQL> shutdown immediate;
Pluggable Database closed.
SQL> startup upgrade;
Pluggable Database opened.
SQL> alter system set MAX_STRING_SIZE='EXTENDED' scope=both;
System altered.
SQL> @?/rdbms/admin/utl32k.sql
Session altered.
...
SQL> shutdown immediate;
Pluggable Database closed.
SQL> startup;
Pluggable Database opened.
SQL> @?/rdbms/admin/utlrp.sql
Session altered.
...
SQL>
```
