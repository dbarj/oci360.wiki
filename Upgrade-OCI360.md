# Introduction

This page will give you a walk-through of how to Upgrade the OCI360 that was installed using Docker on a Compute Instance in your tenancy.

Index:

- [Introduction](#introduction)
- [Pre-requisites](#pre-requisites)
- [Upgrade Steps](#upgrade-steps)
  - [1. Run the OCI360 setup script](#1-run-the-oci360-setup-script)
    - [Optional (change base directory):](#optional-change-base-directory)


# Pre-requisites

Have followed the [Installing OCI360](Install-OCI360) page to deploy it for the first time.

During upgrade process, the target compute instance will need temporarily egress rule on:
- CIDR: 0.0.0.0/0 Port: 443 (to download docker images, oracle database rpm, etc)

After upgrade is completed, you can change the egress rule just to allow Oracle Services, required by the oci-cli communication.

# Upgrade Steps

## 1. Run the OCI360 setup script

Connect as ROOT and run:

```sh
[ROOT]# bash -c "$(curl -L https://raw.githubusercontent.com/dbarj/oci360/master/container/setup_docker.sh)"
```

This step will take about 10-20 minutes. It will download docker images for ol-slim, get Oracle 18cXE edition RPM, setup the database, config the OCI360 tool and finally deploy another container for the apache https access. You can monitor the steps opening another session and checking the OS processes.

### Optional (change base directory):

By default, the OCI360 base directory will be "/u01". If you want to use a different folder, run the following export command **before** calling de setup script above:

```sh
[ROOT]# export OCI360_ROOT_DIR='/u02'
```

Note that the previous executions data from the webpages will be kept untouched. The OCI360 18c XE database will be recreated to guarantee that the last features are included.