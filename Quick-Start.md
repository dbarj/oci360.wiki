### What is OCI360?


### How to run OCI360?

1- First you need to export all your tenancy JSON information into a ZIP file that will be later processed by OCI360 to generate all the reports.

oci_json_export tool is hosted at https://github.com/dbarj/oci-scripts and the step-by-step instructions of how to run it is available at https://www.dbarj.com.br/en/2018/10/howto-backup-oracle-cloud-infrastructure-metadata/.

2- You need to have a 12.2+ database ready. This database will be used by the tool to convert all the JSON files into tables and than a report will be generated over the database.

3- Finally, now all you have to do is call the OCI360 tool that will generate your report.

### Execution example



