# Optional step: Adding audit info in OCI360.

OCI360 has also a full audit report. In order to enable it, you need some extra steps as audit info can take a lot of time and you may also define the time frame you want to collect.

### 1 - GENERATE AUDIT EXPORT

Call the JSON audit exporter tool to export the audit info of your tenancy into a zip file.

```
[oracle@orasrv ~]$ mkdir /home/oracle/oci360_hist/
[oracle@orasrv ~]$ export HIST_ZIP_FILE="/home/oracle/oci360_hist/audit_hist.zip"
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ /home/oracle/oci360/sh/oci_json_audit.sh ALL_REGIONS
Starting region sa-saopaulo-1.
Processing "oci_iam_region-subscription.json" in sa-saopaulo-1.
Processing "oci_iam_compartment.json" in sa-saopaulo-1.
Processing "oci_audit_event.json" in sa-saopaulo-1.
[oracle@orasrv oci360_out]$ ls -l oci_json_audit_*
total 252
-rw-r--r--. 1 oracle oinstall 67200 Dec 31 14:35 oci_json_audit_20200110180005_ap-sydney-1.zip
-rw-r--r--. 1 oracle oinstall 87269 Dec 31 14:39 oci_json_audit_20200110180005_sa-saopaulo-1.zip
-rw-r--r--. 1 oracle oinstall 84418 Dec 31 14:45 oci_json_audit_20200110180005_us-ashburn-1.zip
```

__PS 1: oci_json_audit tool is hosted at https://github.com/dbarj/oci-scripts.__

__PS 2: If the export is taking too much time, try reducing the time frame (3rd and 4th parameters).__

### 2 - MERGE THE AUDIT OUTPUT FILE IF MULTIPLE REGIONS

This step is only valid if you are subscribed to multiple regions and the command above generated multiple zip files (one per region).

The merger shell-script will concatenate all of them into a single zip. In the example below, I'm concatenating 3 region zips in a single file:

```
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ export MERGE_UNIQUE=0
[oracle@orasrv oci360_out]$ /home/oracle/oci360/sh/oci_json_merger.sh "oci_json_audit_20200110180005_*.zip" oci_json_audit_20200110180005.zip
[oracle@orasrv oci360_out]$ unset MERGE_UNIQUE
[oracle@orasrv oci360_out]$ ls -l oci_json_audit_*
total 364
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_audit_20200110180005.zip
-rw-r--r--. 1 oracle oinstall  67200 Dec 31 14:35 oci_json_audit_20200110180005_ap-sydney-1.zip
-rw-r--r--. 1 oracle oinstall  87269 Dec 31 14:39 oci_json_audit_20200110180005_sa-saopaulo-1.zip
-rw-r--r--. 1 oracle oinstall  84418 Dec 31 14:45 oci_json_audit_20200110180005_us-ashburn-1.zip
[oracle@orasrv oci360_out]$ rm -f oci_json_audit_20200110180005_*.zip
[oracle@orasrv oci360_out]$ ls -l
total 124
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_export_20191231130255.zip
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_audit_20200110180005.zip
```

### 3 - MERGE THE AUDIT OUTPUT FILE WITH THE TENANCY EXPORT

In this step you will consolidate your tenancy export zip with the audit export zip and create a single file.

The steps below will concatenate all of them into a single zip

```
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ ls -l
total 124
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_export_20191231130255.zip
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_audit_20200110180005.zip
[oracle@orasrv oci360_out]$ mkdir temp/
[oracle@orasrv oci360_out]$ unzip -d temp/ oci_json_audit_20200110180005.zip
[oracle@orasrv oci360_out]$ cd temp/
[oracle@orasrv temp]$ zip -m ../oci_json_export_20191231130255.zip *.json
[oracle@orasrv temp]$ cd ..
[oracle@orasrv oci360_out]$ rmdir temp/
```
