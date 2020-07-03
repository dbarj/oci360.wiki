# Optional step: Adding portal account metering info in OCI360.

OCI360 has also a full billing report. In order to enable it, you need some extra steps as billing info is taken with direct REST calls to your tenancy IDCS domain, not using oci-cli.

The most secure way to do it is to create a Trusted Application in the IDCS. Check this article to get the steps to create this account: [https://www.dbarj.com.br/en/2019/06/creating-read-only-account-for-rest-billing-access-on-oracle-cloud/](https://www.dbarj.com.br/en/2019/06/creating-read-only-account-for-rest-billing-access-on-oracle-cloud/).

After application is created, export the variables below and call the script:

### 1 - GENERATE BILLING EXPORT

Call the JSON billing exporter tool to export the billing info of your tenancy into a zip file.

```
[oracle@orasrv ~]$ mkdir /home/oracle/oci360_hist/
[oracle@orasrv ~]$ export HIST_ZIP_FILE="/home/oracle/oci360_hist/billing_hist.zip"
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ export CLIENT_ID="xxx"
[oracle@orasrv oci360_out]$ export CLIENT_SECRET="xxx-xxx-xxx-xxx-xxx"
[oracle@orasrv oci360_out]$ export CLIENT_DOMAIN="idcs-xxx"
[oracle@orasrv oci360_out]$ /home/oracle/oci360/sh/oci_json_billing.sh ALL
Processing "oci_cloud_serviceEntitlements.json".
Processing "oci_cloud_serviceResources.json".
Processing "oci_cloud_usageTags.json".
Processing "oci_cloud_usageCost.json".
Processing "oci_cloud_usage.json".
Processing "oci_cloud_usageCostTaggedDaily.json".
Processing "oci_cloud_usageCostTaggedHourly.json".
Processing "oci_cloud_accountDetails.json".
Processing "oci_cloud_checkQuota.json".
Processing "oci_cloud_promotions.json".
Processing "oci_cloud_cloudLimits.json".
[oracle@orasrv oci360_out]$ ls -l oci_json_billing_*
total 252
-rw-r--r--. 1 oracle oinstall 67200 Dec 31 14:35 oci_json_billing_20200110180005.zip
```

__PS 1: oci_json_billing tool is hosted at https://github.com/dbarj/oci-scripts.__

__PS 2: If the export is taking too much time, try reducing the time frame (3rd and 4th parameters).__

### 2 - MERGE THE BILLING OUTPUT FILE WITH THE TENANCY EXPORT

In this step you will consolidate your tenancy export zip with the billing export zip and create a single file.

The merger shell-script will concatenate all of them into a single zip

```
[oracle@orasrv ~]$ cd /home/oracle/oci360_out/
[oracle@orasrv oci360_out]$ ls -l
total 124
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_export_20191231130255.zip
-rw-r--r--. 1 oracle oinstall 123250 Dec 31 14:54 oci_json_billing_20200110180005.zip
[oracle@orasrv oci360_out]$ mkdir temp/
[oracle@orasrv oci360_out]$ unzip -d temp/ oci_json_billing_20200110180005.zip
[oracle@orasrv oci360_out]$ cd temp/
[oracle@orasrv temp]$ zip -m ../oci_json_export_20191231130255.zip *.json
[oracle@orasrv temp]$ cd ..
[oracle@orasrv oci360_out]$ rmdir temp/
```
