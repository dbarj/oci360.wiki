# Introduction

This page will give you a walk-through of how to Deploy the OCI360 on a Compute Instance in your tenancy that will create a new report every X minutes and make it available via web server. The next steps are applicable only if you are planning the OCI360 tool with a local Oracle Database 18c XE. For using it with Oracle Autonomous DB, please check the other topic.

Note that recommended and easier way to go is using docker: [Installing OCI360 Tool](Install-OCI360).

- [Introduction](#introduction)
- [Pre-requisites](#pre-requisites)
- [Installation Steps](#installation-steps)
  - [1. Mount the Attached Block Volume Disk in the new compute](#1-mount-the-attached-block-volume-disk-in-the-new-compute)
  - [2. Create the OS user for OCI360 tool](#2-create-the-os-user-for-oci360-tool)
  - [3. Install the Oracle Database Server](#3-install-the-oracle-database-server)
  - [4. Configure the Oracle Database](#4-configure-the-oracle-database)
  - [5. Take a full backup of the database](#5-take-a-full-backup-of-the-database)
  - [6. Configure oci360 OS profile](#6-configure-oci360-os-profile)
  - [7. Install oci-cli](#7-install-oci-cli)
  - [8. Install jq (json query)](#8-install-jq-json-query)
  - [9. Install and configure apache](#9-install-and-configure-apache)
  - [10. Create the oci360 folders and config files](#10-create-the-oci360-folders-and-config-files)
  - [11. Store database connection info](#11-store-database-connection-info)
    - [11.1 Store user/pass in text format](#111-store-userpass-in-text-format)
    - [11.2 Store user/pass in Wallet](#112-store-userpass-in-wallet)
  - [12. Setup oci-cli](#12-setup-oci-cli)
    - [12.1 Instance_principal method](#121-instance_principal-method)
    - [12.1 API Key method](#121-api-key-method)
  - [13. Deploy OCI360 files in their folders](#13-deploy-oci360-files-in-their-folders)
  - [14. Enable oci360 auto-execution](#14-enable-oci360-auto-execution)
  - [15. Run OCI360 manually and check logs](#15-run-oci360-manually-and-check-logs)
- [Optional Steps](#optional-steps)
  - [16. Add usage info in OCI360:](#16-add-usage-info-in-oci360)
  - [17. Add billing info in OCI360:](#17-add-billing-info-in-oci360)


# Pre-requisites

Deploy a new server with the following specifications in OCI:

- Oracle Linux 7.6 or higher
- Minimal Shape. VM.Standard.E2.1 - 1 Core OCPU, 8 GB Memory
- Root Disk = 50GB
- Attached Block Volume Disk = 100GB
  - This space will be used by OCI360 output and Oracle Database 18c XE.
- Public IP is not recommended

For security reasons, it's recommended to:

- KEEP SELinux running in enforcing mode. No need to stop it.
- KEEP iptables/firewalld service running. No need to stop it.

# Installation Steps

## 1. Mount the Attached Block Volume Disk in the new compute

First, ensure your disk is detect by OS. If not, run ISCSIADM commands.

You can check it with lsblk command:

```sh
[ROOT]# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb      8:16   0  100G  0 disk
sda      8:0    0 46.6G  0 disk
├─sda2   8:2    0    8G  0 part [SWAP]
├─sda3   8:3    0 38.4G  0 part /
└─sda1   8:1    0  200M  0 part /boot/efi
```

As you can see above, a new disk was detected.

Now let's create a lvm volume to manage and format it.

```sh
[ROOT]# pvcreate /dev/sdb
  Physical volume "/dev/sdb" successfully created.
[ROOT]# vgcreate vg_ora /dev/sdb
  Volume group "vg_ora" successfully created
[ROOT]# lvcreate -n lv_ora -l 100%FREE vg_ora
  Logical volume "lv_ora" created.
[ROOT]# mkfs.xfs /dev/vg_ora/lv_ora
meta-data=/dev/vg_ora/lv_ora     isize=256    agcount=4, agsize=3276544 blks
         =                       sectsz=4096  attr=2, projid32bit=1
         =                       crc=0        finobt=0, sparse=0, rmapbt=0, reflink=0
data     =                       bsize=4096   blocks=13106176, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=6399, version=2
         =                       sectsz=4096  sunit=1 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0 
```

Time to mount the disk:

```sh
[ROOT]# mkdir /u01
[ROOT]# mount /dev/vg_ora/lv_ora /u01
```

Get the UUID and add the volume to fstab for auto-mount on boot.

```sh
[ROOT]# blkid /dev/vg_ora/lv_ora
/dev/vg_ora/lv_ora: UUID="4b3ef26a-1480-4052-942b-66100cbb4eb1" TYPE="xfs" 
```

Now add to fstab:

```sh
[ROOT]# echo "UUID=$(blkid -s UUID -o value /dev/vg_ora/lv_ora) /u01 xfs defaults,_netdev,_netdev 0 0" >> /etc/fstab
```

Umount and mount to test:

```sh
[ROOT]# umount /u01
[ROOT]# mount /u01
```

## 2. Create the OS user for OCI360 tool

Create the OCI360 user:

```sh
[ROOT]# useradd -g users -m -d /u01/oci360/ oci360
[ROOT]# ls -la /u01/
total 4
drwxr-xr-x.  3 root   root    20 May 20 15:31 .
dr-xr-xr-x. 18 root   root  4096 May 20 15:15 ..
drwx------.  2 oci360 users   62 May 20 15:31 oci360
```

## 3. Install the Oracle Database Server

First, you have to install the oracle-database-preinstall yum package to deploy all the pre-requirements:

```sh
[ROOT]# yum -y install oracle-database-preinstall-18c.x86_64
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
...
Complete!
```

Next, download Oracle 18c XE from [https://www.oracle.com/technetwork/database/database-technologies/express-edition/downloads/index.html](https://www.oracle.com/technetwork/database/database-technologies/express-edition/downloads/index.html)

You can download it straight to the server using wget, if you get the download link after the download starts on your browser.

The URL below is just an example. **Don't use it or it will fail**. You will need to get a new one using the steps above.

```sh
[ROOT]# wget -nv -O oracle-database-xe-18c-1.0-1.x86_64.rpm https://download.oracle.com/otn/linux/oracle18c/xe/oracle-database-xe-18c-1.0-1.x86_64.rpm?AuthParam=1568145465_8abb32d0dbc510735e9ecaa5e95064c2
Saving to: ‘oracle-database-xe-18c-1.0-1.x86_64.rpm’
```

For security reasons, check if the file checksum is correct:

**308c044444342b9a3a8d332c68b12c540edf933dc8162d8eda3225e662433f1b**

```sh
[ROOT]# sha256sum oracle-database-xe-18c-1.0-1.x86_64.rpm
308c044444342b9a3a8d332c68b12c540edf933dc8162d8eda3225e662433f1b  oracle-database-xe-18c-1.0-1.x86_64.rpm
```

Now you can safely install the Oracle 18c XE RPM:

```sh
[ROOT]# yum -y localinstall oracle-database-xe-18c-1.0-1.x86_64.rpm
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

## 4. Configure the Oracle Database

For OCI360, we will need an exclusive PDB for it. Oracle 18c XE edition installation will create a single PDB named **xepdb1** that we will use to store our OCI360.

Now configure your new database:

```sh
[ROOT]# /etc/init.d/oracle-xe-18c configure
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

```sh
[ROOT]# systemctl enable oracle-xe-18c
oracle-xe-18c.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig oracle-xe-18c on
```

Let's move the database to our new mounting point to to decrease space used in root. First, stop it and ensure there is no process running as oracle user.

```sh
[ROOT]# service oracle-xe-18c stop
Shutting down Oracle Database instance XE.
Oracle Database instance XE shut down.
Stopping Oracle Net Listener.
Oracle Net Listener stopped.

[ROOT]# ps -fu oracle
UID        PID  PPID  C STIME TTY          TIME CMD
```

Now move the oracle files to the new mounting point, create a symlink and startup the database again.

```sh
[ROOT]# mv /opt/oracle/ /u01/
```

Ensure the folder is moved before going to the next step!

```sh
[ROOT]# ln -s /u01/oracle/ /opt/oracle
[ROOT]# service oracle-xe-18c start
Starting Oracle Net Listener.
Oracle Net Listener started.
Starting Oracle Database instance XE.
Oracle Database instance XE started.

[ROOT]# ps -fu oracle | grep pmon
oracle   16725     1  0 20:53 ?        00:00:00 xe_pmon_XE
```

Add to the oracle account the default database info to allow fast connection.

```sh
[ROOT]# su - oracle
[ORACLE]$ echo 'export ORACLE_HOME=/opt/oracle/product/18c/dbhomeXE' >> ~/.bash_profile
[ORACLE]$ echo 'export PATH=$PATH:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch' >> ~/.bash_profile
[ORACLE]$ echo 'export ORACLE_SID=XE' >> ~/.bash_profile
[ORACLE]$ . ~/.bash_profile
```

Test connection:

```sh
[ORACLE]$ sqlplus /nolog
SQL> conn sys/oracle@localhost:1521/xepdb1 as sysdba
Connected.
SQL> show pdbs

    CON_ID                       CON_NAME  OPEN MODE RESTRICTED
---------- ------------------------------ ---------- ----------
         3                         XEPDB1 READ WRITE NO
SQL>
```

Enable Extended String for the pluggable database. This is required by OCI360.

```sql
[ORACLE]$ sqlplus /nolog
SQL> conn sys/oracle@localhost:1521/xepdb1 as sysdba
Connected.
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

Create a schema to handle the OCI360 tables for your tenancy. To use the least privilege principle, just give the grants below instead of DBA:

```sql
[ORACLE]$ sqlplus /nolog
SQL> conn sys/oracle@localhost:1521/xepdb1 as sysdba
Connected.
SQL> create user OCI360 identified by "xxx";
User created.
SQL> alter user OCI360 default tablespace USERS quota unlimited on USERS;
User altered.
SQL> grant CREATE SESSION, ALTER SESSION, CREATE SEQUENCE, CREATE TABLE, CREATE VIEW to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.GV_$INSTANCE to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.GV_$OSSTAT to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.GV_$SYSTEM_PARAMETER2 to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$DATABASE to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$INSTANCE to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$PARAMETER to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$PARAMETER2 to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$PROCESS to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$SESSION to OCI360;
Grant succeeded.
SQL> grant SELECT on SYS.V_$SYSTEM_PARAMETER2 to OCI360;
Grant succeeded.
SQL> grant EXECUTE on SYS.DBMS_LOCK to OCI360;
Grant succeeded.
SQL> grant EXECUTE on SYS.UTL_FILE to OCI360;
Grant succeeded.
SQL> create directory OCI360_DIR as '/u01/oci360/oci360_tool/out/';
Directory created.
SQL> grant READ, WRITE, EXECUTE on directory OCI360_DIR to OCI360;
Grant succeeded.
```

## 5. Take a full backup of the database

As this database will be running in no archivelog and may corrupt, it's advisable to take a full backup so it can be very fast provisioned if necessary.

```sh
[ORACLE]$ mkdir /u01/oracle/backup/
[ORACLE]$ rman target /

Recovery Manager: Release 18.0.0.0.0 - Production
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle and/or its affiliates.  All rights reserved.

connected to target database: XE (DBID=2899764316)

RMAN> CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '/u01/oracle/backup/%F';

new RMAN configuration parameters:
CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '/u01/oracle/backup/%F';
new RMAN configuration parameters are successfully stored

RMAN> CONFIGURE COMPRESSION ALGORITHM 'HIGH' AS OF RELEASE 'DEFAULT' OPTIMIZE FOR LOAD FALSE;

new RMAN configuration parameters:
CONFIGURE COMPRESSION ALGORITHM 'HIGH' AS OF RELEASE 'DEFAULT' OPTIMIZE FOR LOAD FALSE;
new RMAN configuration parameters are successfully stored

RMAN> shutdown immediate;

database closed
database dismounted
Oracle instance shut down

RMAN> startup mount;

connected to target database (not started)
Oracle instance started
database mounted

Total System Global Area    1610612704 bytes

Fixed Size                     8896480 bytes
Variable Size                520093696 bytes
Database Buffers            1073741824 bytes
Redo Buffers                   7880704 bytes

RMAN> BACKUP AS COMPRESSED BACKUPSET
FORMAT '/u01/oracle/backup/%d_D_%T_%u_s%s_p%p' FULL DATABASE
CURRENT CONTROLFILE FORMAT '/u01/oracle/backup/%d_C_%T_%u'
SPFILE FORMAT '/u01/oracle/backup/%d_S_%T_%u';

Starting backup at 10-SEP-19
...
Finished backup at 10-SEP-19

Starting Control File and SPFILE Autobackup at 10-SEP-19
piece handle=/opt/oracle/product/18c/dbhomeXE/dbs/c-2899764316-20190910-00 comment=NONE
Finished Control File and SPFILE Autobackup at 10-SEP-19

RMAN> 
```

Checking the backup files and size:

```sh
[ORACLE]$ cd /u01/oracle/backup/
[ORACLE]$ ls -lah *
-rw-r-----. 1 oracle oinstall 1.1M Sep 10 21:32 XE_C_20190910_04ubekij
-rw-r-----. 1 oracle oinstall 219M Sep 10 21:29 XE_D_20190910_01ubekaj_s1_p1
-rw-r-----. 1 oracle oinstall 127M Sep 10 21:30 XE_D_20190910_02ubekeg_s2_p1
-rw-r-----. 1 oracle oinstall 125M Sep 10 21:31 XE_D_20190910_03ubekgi_s3_p1
-rw-r-----. 1 oracle oinstall 112K Sep 10 21:32 XE_S_20190910_05ubekil
-rw-r-----. 1 oracle oinstall 1.1M Sep 10 21:32 c-2892044989-20190910-01
[ORACLE]$ du -sh ./
471M ./
```

Nice, the backup is now just using 471M and will allow a fast database redeployment if a recreation is required.

Don't forget to put the database in open state again:

```sql
[ORACLE]$ sqlplus /nolog
SQL> conn / as sysdba
Connected.
SQL> show pdbs

    CON_ID                       CON_NAME  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
         2                       PDB$SEED    MOUNTED
         3                         XEPDB1    MOUNTED
SQL> alter database open;
```

## 6. Configure oci360 OS profile

Add to the oci360 account the ORACLE_HOME and PATH info on its profile.

```sh
[ROOT]# su - oci360
[OCI360]$ echo 'export ORACLE_HOME=/opt/oracle/product/18c/dbhomeXE' >> ~/.bash_profile
[OCI360]$ echo 'export PATH=$PATH:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch' >> ~/.bash_profile
[OCI360]$ echo 'export ORACLE_SID=XE' >> ~/.bash_profile
[OCI360]$ . ~/.bash_profile
```

Test the connection:

```sql
[OCI360]$ sqlplus /nolog
SQL> conn oci360/xxx@localhost:1521/xepdb1
Connected.
SQL>
```

## 7. Install oci-cli

The extractor phase of oci360 requires oci-cli binary to be proper installed.

In order to RUN oci-cli and reach the REST API endpoints, the compute instance must either have:

1. Route to Service Gateway to run oci-cli privately.
   Choose the target type and the service CIDR label 'All \&lt;region\&gt; Services in Oracle Services Network'. Check this link for more details: [https://blogs.oracle.com/cloud-infrastructure/access-oracle-services-privately-with-a-service-gateway](https://blogs.oracle.com/cloud-infrastructure/access-oracle-services-privately-with-a-service-gateway)
2. Route to public internet websites ending with: \*.oraclecloud.com

After one of the two options above is delivered to your compute, we can proceed with the oci-cli installation.

```sh
[ROOT]# yum -y install python-oci-cli
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
...
Complete!
[ROOT]# oci -v
2.6.3
```

Only if the command above **does not work** , you can also deploy it manually. Check https://github.com/oracle/oci-cli for more details.

```sh
[OCI360]$ wget -nv https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh
Saving to: ‘install.sh’
...
[OCI360]$ bash install.sh --accept-all-defaults --exec-dir ~/oracle-cli/bin/ --install-dir ~/oracle-cli/lib/
Downloading Oracle Cloud Infrastructure CLI install script from https://raw.githubusercontent.com/oracle/oci-cli/v2.5.15/scripts/install/install.py to /tmp/oci_cli_install_tmp_oHpp.
-- Installation successful.
-- Run the CLI with /home/oracle/oracle-cli/bin/oci -help
...
[OCI360]$ /home/oracle/oracle-cli/bin/oci -v
2.6.4
```

## 8. Install jq (json query)

Also, you will require jq ([https://stedolan.github.io/jq/](https://stedolan.github.io/jq/)) to handle the json parsing:

```sh
[ROOT]# yum -y install jq
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
...
Complete!
[ROOT]# jq -V
jq-1.6
```

If the command above does not work, you can also deploy it manually:

```sh
[OCI360]$ mkdir ~/bin/
[OCI360]$ wget -nv -O ~/bin/jq https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64
[OCI360]$ chmod +x ~/bin/jq
[OCI360]$ ~/bin/jq -V
jq-1.6
```

## 9. Install and configure apache

Apache will be used by oci360 to show the generated reports in a web server.

```sh
[ROOT]# yum -y install httpd
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
...
Complete!
```

Next, let's create the folder where the oci360 output will be stored. I've created it on /u01/ to offload ROOT filesystem:

```sh
[ROOT]# mkdir /u01/www/
[ROOT]# ln -s /u01/www/ /var/www/oci360
[ROOT]# chown -R oci360: /u01/www/
```

If you have SELinux enabled, you must tell the context for new files in order to allow apache to work:

```sh
[ROOT]# semanage fcontext -a -e /var/www/html /u01/www
[ROOT]# restorecon -R -v /u01/www
```

Now let's create a simple password only to protect the http access. Note that in the example below, the user for this case will be **oci360** :

```sh
[ROOT]# htpasswd -c /etc/httpd/.htpasswd oci360
New password:
Re-type new password:
Adding password for user oci360
```

Configure the new oci360 folder on apache (copy and paste all the lines from cat until EOF):

```sh
[ROOT]# cat << 'EOF' > /etc/httpd/conf.d/oci360.conf
Alias /oci360 "/var/www/oci360/"
<Directory "/var/www/oci360">
  Options +Indexes
  AllowOverride All
  Require all granted
  Order allow,deny
  Allow from all
</Directory>
EOF
```

Now let's protect the oci360 folder with the password created 2 steps behind (copy and paste all the lines from cat until EOF):

```sh
[ROOT]# cat << 'EOF' > /var/www/oci360/.htaccess
AuthType Basic
AuthName "Restricted Content"
AuthUserFile /etc/httpd/.htpasswd
Require valid-user
EOF
```

Let's now enable firewall port for apache, enable and start the service:

```sh
[ROOT]# firewall-cmd --add-service=http
success
[ROOT]# firewall-cmd --permanent --add-service=http
success
[ROOT]# systemctl enable httpd
Created symlink from /etc/systemd/system/multi-user.target.wants/httpd.service to /usr/lib/systemd/system/httpd.service.
[ROOT]# service httpd restart
Redirecting to /bin/systemctl restart httpd.service
```

## 10. Create the oci360 folders and config files

OCI360 tool will run under oci360 account. Create the required folders:

```sh
[ROOT]# sudo su - oci360
[OCI360]$ mkdir ~/oci360_tool/
[OCI360]$ mkdir ~/oci360_tool/{log,app,out,exp,scripts}
```

## 11. Store database connection info

Now you need to create a file to store the credentials to connect on the DB instance that you have configured and that will be used for OCI360. You have 2 options:

- Create the file with your user/password in text format. If the chosen DB is a XE, and only used by OCI360, this is usually not an issue.
- Create the file without the password in text format and use Oracle Wallet to secured store it.

### 11.1 Store user/pass in text format

Set the connection string for your xepdb1 in oci360.cfg file:

```sh
[OCI360]$ echo "v_conn='oci360/xxx@localhost:1521/xepdb1'" > ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ chmod 600 ~/oci360_tool/scripts/oci360.cfg
```

Now test it:

```sh
[OCI360]$ . ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ sqlplus ${v_conn}

SQL*Plus: Release 18.0.0.0.0 - Production on Wed Sep 11 12:55:02 2019
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle.  All rights reserved.


Connected to:
Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0

SQL>
```

### 11.2 Store user/pass in Wallet

To store it in Oracle Wallet, you will first need to create the wallet file:

First let's create the wallet to store the password:

```sh
[OCI360]$ orapki wallet create -wallet ~/oci360_tool/scripts/ -auto_login_local
Oracle PKI Tool Release 18.0.0.0.0 - Production
Version 18.1.0.0.0
Copyright (c) 2004, 2017, Oracle and/or its affiliates. All rights reserved.

Enter password: <<< wallet password
Enter password again: <<< wallet password
Operation is successfully completed.
```

Now let's add the password to it:

```sh
[OCI360]$ mkstore -wrl ~/oci360_tool/scripts/ -createCredential oci360xe oci360
Oracle Secret Store Tool Release 18.0.0.0.0 - Production
Version 18.1.0.0.0
Copyright (c) 2004, 2017, Oracle and/or its affiliates. All rights reserved.

Your secret/Password is missing in the command line
Enter your secret/Password:  <<< oci360 password
Re-enter your secret/Password: <<< oci360 password
Enter wallet password: <<< wallet password
```

As you can see above, oci360xe is our alias. Now we need to create a local tnsnames config for it:

```sh
[OCI360]$ echo 'OCI360XE=(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=localhost)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=xepdb1)))' > ~/oci360_tool/scripts/tnsnames.ora
[OCI360]$ chmod 600 ~/oci360_tool/scripts/tnsnames.ora
```

Now let's create a local sqlnet config to point to our wallet (copy and paste all the lines from cat until EOF):

```sh
[OCI360]$ cat << 'EOF' > ~/oci360_tool/scripts/sqlnet.ora
WALLET_LOCATION=(SOURCE=(METHOD=FILE)(METHOD_DATA=(DIRECTORY=/u01/oci360/oci360_tool/scripts)))
SQLNET.WALLET_OVERRIDE = TRUE
EOF
```

Set the connection string for your xepdb1 in oci360.cfg file:

```sh
[OCI360]$ echo "export TNS_ADMIN=$HOME/oci360/scripts" >> ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ echo "v_conn='/@oci360xe'" >> ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ chmod 600 ~/oci360_tool/scripts/oci360.cfg
```

Now test it:

```sh
[OCI360]$ . ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ sqlplus ${v_conn}

SQL*Plus: Release 18.0.0.0.0 - Production on Wed Sep 11 12:55:02 2019
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle.  All rights reserved.


Connected to:
Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0

SQL>
```

## 12. Setup oci-cli

Now it's time to setup your oci-cli utility so the export phase of oci360 can run without any issues. To do that, you have 2 options:

- Make oci-cli authenticate to the API using instance_principal method (if this host in inside the OCI tenancy that you are reading from)
- Create a read-only user in your OCI web console tenancy and authenticate through API Key.

### 12.1 Instance_principal method

In instance_principal method, the oci-cli connect to the OCI internally and thus don't need to connect though the internet. Only to the Service Gateway.

First, set the OCI_CLI_AUTH variable in your bash_profile to define the new default authentication method.

```sh
[OCI360]$ echo 'export OCI_CLI_AUTH=instance_principal' >> ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ . ~/oci360_tool/scripts/oci360.cfg
```

Now, create a ~/.oci/config file, specifying into it just your tenancy OCID and the default region (copy and paste all the lines from cat until EOF):

```sh
[OCI360]$ mkdir ~/.oci/
[OCI360]$ cat << 'EOF' > ~/.oci/config
[DEFAULT]
tenancy=ocid1.tenancy.oc1..xxx
region=us-ashburn-1
EOF
[OCI360]$ chmod 600 ~/.oci/config
```

That's all you need to set in your compute side. Now you need to tell your tenancy that this compute can make REST API calls using the internal API.

Now, connect on OCI web-console and create:

1. Dynamic Group, named OCI360_DG with the simple rule include your own machine OCID:
      1. Name: OCI360_DG
      2. Description: Group to handle oci-cli calls from the host of OCI360.
      3. Rule:
         - instance.id = 'ocid1.instance.oc1.iad.xxx' (Your Compute OCID)
2. Policy, named OCI360_Policy with the simple rule include your own machine OCID:
   1. Name: OCI360_Policy
   2. Description: Policy to handle oci-cli calls from the host of OCI360.
   3. Rule:
      - allow dynamic-group OCI360_DG to read all-resources in tenancy

More info at: [https://docs.cloud.oracle.com/iaas/Content/Identity/Tasks/managingdynamicgroups.htm](https://docs.cloud.oracle.com/iaas/Content/Identity/Tasks/managingdynamicgroups.htm)

Now test it:

```sh
[OCI360]$ ~/oci360_tool/app/sh/oci_json_export.sh Comp-Instances
{
  "data": [
...
```

### 12.1 API Key method

For this option, check this article that will show how to create a readonly user for your tenancy: [https://www.dbarj.com.br/en/2018/09/creating-a-read-only-user-in-oracle-cloud-infrastructure/](https://www.dbarj.com.br/en/2018/09/creating-a-read-only-user-in-oracle-cloud-infrastructure/)


## 13. Deploy OCI360 files in their folders

This step is to finally deploy the OCI360 tool in your system. The OCI360 github repo must be copied to your ~/oci360_tool/app/ folder:

```sh
[OCI360]$ cd ~/oci360_tool/
[OCI360]$ rm -rf ~/oci360_tool/app/
[OCI360]$ wget -nv -O oci360.zip https://github.com/dbarj/oci360/archive/master.zip
2020-06-25 13:41:25 URL:https://codeload.github.com/dbarj/oci360/zip/master [812224] -> "oci360.zip" [1]
[OCI360]$ unzip oci360.zip
[OCI360]$ mv ~/oci360_tool/oci360-master/ ~/oci360_tool/app/
```

Copy the ~/oci360_tool/app/sh/oci360_cron.sh to ~/oci360/scripts/oci360_run.sh

```sh
[OCI360]$ cp ~/oci360_tool/app/sh/oci360_cron.sh  ~/oci360_tool/scripts/oci360_run.sh 
```

If you check the oci360_run.sh contents, you will note some "v_retention_*" variables:

- If you want to change their values, <ins>declare them in oci360.cfg file</ins>. If you change their values in oci360_run.sh, you will lose the changes when the tool gets updated. Example:

```sh
[OCI360]$ echo "v_audit_period=10" >> ~/oci360_tool/scripts/oci360.cfg
```

- Change them to &quot;0&quot; to disable the collection.

The tool is deployed. Now all we need is to run it.

## 14. Enable oci360 auto-execution

Before running it for the first time, create an auto-execution entry in you crontab. You may adjust how often it will execute (/6 = every 6 hours. /12 = every 12 hours):

```sh
[OCI360]$ crontab -l > mycron
no crontab for oci360
[OCI360]$ echo '00 */6 * * * /usr/bin/sh /u01/oci360/oci360_tool/scripts/oci360_run.sh' >> mycron
[OCI360]$ crontab mycron
[OCI360]$ rm -f mycron
```

Checking..

```sh
[OCI360]$ crontab -l
00 */6 * * * /usr/bin/sh /u01/oci360/oci360/scripts/oci360_run.sh
```

## 15. Run OCI360 manually and check logs

Let's do a trial run. We will simple run the crontab line in nohup mode:

```sh
[OCI360]$ nohup /usr/bin/sh ~/oci360_tool/scripts/oci360_run.sh &
[OCI360]$ tail -f ~/oci360_tool/log/run.*.log
```

After it completes, now you can test the output accessing your server at: [http://YOURSERVER/oci360/](http://YOURSERVER/oci360/)

The output will also be in a zip format and available at ~/oci360_tool/out/processed/

# Optional Steps

## 16. Add usage info in OCI360:

To add usage info in OCI360, the created account used by your oci-cli must also be granted privileges to access tenancy usage info. For more details about giving that privilege, check: [https://docs.cloud.oracle.com/en-us/iaas/Content/Billing/Tasks/accessingusagereports.htm](https://docs.cloud.oracle.com/en-us/iaas/Content/Billing/Tasks/accessingusagereports.htm) and [https://docs.cloud.oracle.com/en-us/iaas/Content/GSG/Concepts/costs.htm](https://docs.cloud.oracle.com/en-us/iaas/Content/GSG/Concepts/costs.htm).


## 17. Add billing info in OCI360:

OCI360 has also a full billing report. In order to enable it, you need some extra steps as billing info is taken with direct REST calls to your tenancy IDCS domain, not using oci-cli.

The most secure way to do it is to create a Trusted Application in the IDCS. Check this article to get the steps to create this account: [https://www.dbarj.com.br/en/2019/06/creating-read-only-account-for-rest-billing-access-on-oracle-cloud/](https://www.dbarj.com.br/en/2019/06/creating-read-only-account-for-rest-billing-access-on-oracle-cloud/).

After application is created, create the oci360.cfg file in the scripts folder with the variables below. Fill them with the corresponding ones for your tenancy (copy and paste all the lines from cat until EOF):

```sh
[OCI360]$ cat << 'EOF' >> ~/oci360_tool/scripts/oci360.cfg
export CLIENT_ID="c18e050ae7c32a4994c26252b8adf703"
export CLIENT_SECRET="e7c32a49-219b-4fda-a404-252b8adf70302"
export CLIENT_DOMAIN="idcs-50ae7c32a4994c2625250ae7c32a4994"
EOF
[OCI360]$ chmod 600 ~/oci360_tool/scripts/oci360.cfg
```

To test if it's working:

```sh
[OCI360]$ . ~/oci360_tool/scripts/oci360.cfg
[OCI360]$ ~/oci360_tool/app/sh/oci_json_billing.sh serviceEntitlements
```