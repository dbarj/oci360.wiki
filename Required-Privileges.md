To run OCI360 tool and handle all the metadata, you need to have a database user with the following required privileges:

### System Privileges ###

The following system privileges are required:

- CREATE SESSION
- ALTER SESSION
- CREATE SEQUENCE
- CREATE TABLE
- CREATE VIEW

### Tablespace Quota ######

You need to give to the user quota on his default tablespace:
- ALTER USER XXX DEFAULT TABLESPACE YYY QUOTA UNLIMITED ON YYY;

### Object Privileges ###

The following object privileges are required:

- SELECT ON SYS.GV_$INSTANCE
- SELECT ON SYS.GV_$OSSTAT
- SELECT ON SYS.GV_$SYSTEM_PARAMETER2
- SELECT ON SYS.V_$DATABASE
- SELECT ON SYS.V_$INSTANCE
- SELECT ON SYS.V_$PARAMETER
- SELECT ON SYS.V_$PARAMETER2
- SELECT ON SYS.V_$PROCESS
- SELECT ON SYS.V_$SESSION
- SELECT ON SYS.V_$SYSTEM_PARAMETER2
- EXECUTE ON SYS.DBMS_LOCK
- EXECUTE ON SYS.UTL_FILE

_PS: SYS.UTL_FILE is required to read/write the JSON files from directories and load within DB tables._

### Optional Privileges ###

The tool will read the JSON files from the directory where the OCI360 output is located.

So you can either previously CREATE the directory and give the account READ/WRITE privileges OR give the account CREATE/DROP ANY DIRECTORY (folders will be dinamically created during execution).

- CREATE DIRECTORY ZZZ AS '/.../';
- GRANT READ, WRITE ON DIRECTORY ZZZ TO XXX;

OR

- CREATE ANY DIRECTORY
- DROP ANY DIRECTORY

### Example ###

Creating a schema to handle the OCI360 objects and execute the tool. In this example, the schema name will be OCI360ACC:

```sql
[ORACLE]$ sqlplus sys/xxx@localhost:1521/xepdb1 as sysdba
SQL> create user OCI360ACC identified by "xxx";
User created.

SQL> alter user OCI360ACC default tablespace USERS quota unlimited on USERS;
User altered.

SQL> grant CREATE SESSION, ALTER SESSION, CREATE SEQUENCE, CREATE TABLE, CREATE VIEW to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.GV_$INSTANCE to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.GV_$OSSTAT to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.GV_$SYSTEM_PARAMETER2 to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$DATABASE to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$INSTANCE to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$PARAMETER to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$PARAMETER2 to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$PROCESS to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$SESSION to OCI360ACC;
Grant succeeded.

SQL> grant SELECT on SYS.V_$SYSTEM_PARAMETER2 to OCI360ACC;
Grant succeeded.

SQL> grant EXECUTE on SYS.DBMS_LOCK to OCI360ACC;
Grant succeeded.

SQL> grant EXECUTE on SYS.UTL_FILE to OCI360ACC;
Grant succeeded.

SQL> create directory OCI360DIR as '/home/oracle/oci360_out/';
Directory created.

SQL> grant READ,WRITE on directory OCI360DIR to OCI360ACC;
Grant succeeded.
```