Installing Oracle Database 18c XE for OCI360

OCI360 works over Oracle Database 18c XE. This section will show how to install and deploy an 18c XE for OCI360.

## Preparing the DB server ##

First, you have to install the oracle-database-preinstall yum package to deploy all the pre-requirements:
```bash
[ROOT]$ yum -y install oracle-database-preinstall-18c.x86_64
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
...
Complete!
```

Next, download Oracle 18c XE from https://www.oracle.com/technetwork/database/database-technologies/express-edition/downloads/index.html

For security reasons, check if the file checksum is correct: *308c044444342b9a3a8d332c68b12c540edf933dc8162d8eda3225e662433f1b*

```bash
[ROOT]$ sha256sum oracle-database-xe-18c-1.0-1.x86_64.rpm
308c044444342b9a3a8d332c68b12c540edf933dc8162d8eda3225e662433f1b  oracle-database-xe-18c-1.0-1.x86_64.rpm
```

## Installing the DB server ##

Now you can safely install the Oracle 18c XE RPM:
```bash
[ROOT]$ yum -y localinstall oracle-database-xe-18c-1.0-1.x86_64.rpm
Loaded plugins: langpacks, ulninfo
Examining oracle-database-xe-18c-1.0-1.x86_64.rpm: oracle-database-xe-18c-1.0-1.x86_64
Marking oracle-database-xe-18c-1.0-1.x86_64.rpm to be installed
Resolving Dependencies
--> Running transaction check
---> Package oracle-database-xe-18c.x86_64 0:1.0-1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved
...
```

## Configuring the DB server ##

```bash
[ROOT]$ /etc/init.d/oracle-xe-18c configure
Specify a password to be used for database accounts. Oracle recommends that the password entered should be at least 8 characters in length, contain at least 1 uppercase character, 1 lower case character and 1 digit [0-9]. Note that the same password will be used for SYS, SYSTEM and PDBADMIN accounts: <<< sys password
Confirm the password: <<< sys password
Configuring Oracle Listener.
Listener configuration succeeded.
Configuring Oracle Database XE.
Enter SYS user password:
********
Enter SYSTEM user password:
*****
Enter PDBADMIN User Password:
*******
Prepare for db operation
7% complete
Copying database files
29% complete
Creating and starting Oracle instance
30% complete
31% complete
34% complete
38% complete
41% complete
43% complete
Completing Database Creation
47% complete
50% complete
Creating Pluggable Databases
54% complete
71% complete
Executing Post Configuration Actions
93% complete
Running Custom Scripts
100% complete
Database creation complete. For details check the logfiles at:
 /opt/oracle/cfgtoollogs/dbca/XE.
Database Information:
Global Database Name:XE
System Identifier(SID):XE
Look at the log file "/opt/oracle/cfgtoollogs/dbca/XE/XE.log" for further details.

Connect to Oracle Database using one of the connect strings:
     Pluggable database: rj-oci360-259/XEPDB1
     Multitenant container database: rj-oci360-259
Use https://localhost:5500/em to access Oracle Enterprise Manager for Oracle Database XE
```

Enable the service auto-start option:
```bash
[ROOT]$ systemctl enable oracle-xe-18c
oracle-xe-18c.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig oracle-xe-18c on
```

It is recommended to move the database to another mounting point to to decrease space used in /opt/.
First, stop it and ensure there is no process running as oracle user:
```bash
[ROOT]$ service oracle-xe-18c stop
Shutting down Oracle Database instance XE.
Oracle Database instance XE shut down.
Stopping Oracle Net Listener.
Oracle Net Listener stopped.
[ROOT]$ ps -fu oracle
UID        PID  PPID  C STIME TTY          TIME CMD
```

Now move the oracle files to the new mounting point, create a symlink and startup the database again. 
```bash
[ROOT]$ mv /opt/oracle/ /u01/
[ROOT]$ ln -s /u01/oracle/ /opt/oracle
[ROOT]$ service oracle-xe-18c start
Starting Oracle Net Listener.
Oracle Net Listener started.
Starting Oracle Database instance XE.
Oracle Database instance XE started.
[ROOT]$ ps -fu oracle | grep pmon
oracle   16725     1  0 20:53 ?        00:00:00 xe_pmon_XE
```

Add to the oracle account the default database info to allow fast connection.
```bash
[ROOT]$ su - oracle
[ORACLE]$ echo 'export ORACLE_HOME=/opt/oracle/product/18c/dbhomeXE' >> ~/.bash_profile
[ORACLE]$ echo 'export PATH=$PATH:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch' >> ~/.bash_profile
[ORACLE]$ echo 'export ORACLE_SID=XE' >> ~/.bash_profile
[ORACLE]$ . ~/.bash_profile
```

Test connection:
```bash
[ORACLE]$ sqlplus sys/xxx@localhost:1521/xepdb1 as sysdba
SQL*Plus: Release 18.0.0.0.0 - Production
Version 18.4.0.0.0
Copyright (c) 1982, 2018, Oracle.  All rights reserved.
Connected to:
Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0
SQL> show pdbs
    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 XEPDB1			  READ WRITE NO
SQL>
```
