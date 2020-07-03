# Optional step: Adding usage and costs info in OCI360.

OCI360 has also a full cost & usage report. In order to enable it, you need some extra steps as usage info can take a lot of time and you may also define the time frame you want to collect.

### 1 - GENERATE USAGE EXPORT

Call the CSV usage exporter tool to export the utilization info of your tenancy into a zip file.

```
[oracle@orasrv ~]$ mkdir /home/oracle/oci360_hist/
[oracle@orasrv ~]$ export HIST_ZIP_FILE="/home/oracle/oci360_hist/usage_hist.zip"
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ /home/oracle/oci360/sh/oci_csv_usage.sh -r
- Start Date: 2020-05-31 00:00:00.
- Final Date: 2020-06-30 23:59:59.
- Tenancy OCID is ocid1.tenancy.oc1..aaaaaaaaunn73emggesayznwlqeunvmbsmbtgzbigd67mtjwbu2doq44igna.
- Generating file list...
- Getting reports/cost-csv/0001000000025575.csv.gz created on 2020-06-03T02:07:54.098000+00:00.
...
- Getting reports/usage-csv/0001000000207029.csv.gz created on 2020-05-31T20:25:54.799000+00:00.
...
- All files were successfully compressed inside oci_csv_usage_20200630030208.zip.
[oracle@orasrv oci360_out]$ ls -l oci_csv_usage_*
total 252
-rw-r--r--. 1 oracle oinstall 67200 Dec 31 14:35 oci_csv_usage_20200630030208.zip.
```

__PS 1: oci_csv_usage tool is hosted at https://github.com/dbarj/oci-scripts.__

__PS 2: If the export is taking too much time, try reducing the time frame (3rd and 4th parameters).__
