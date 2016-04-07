#oVirt Storage and Network

Revised: April 4, 2016

Article 10 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Storage
When creating storage domains, you must create a Data domain, first. You will need at least one Data domain and ISO domain.

###Data Storage Domain
The Data Storage domain is used to store virtual machines files.

1. Connect to oVirt and authenticate to the Administration Portal
1. Select the "Storage" tab
1. Select "New Domain" button
1. Data Center: Default
1. Domain Function: Data
1. Storage Type: NFS
1. Use Host: hosted_engine_1 (or _2)
1. Name: datadom
1. Description: Data Storage Domain
1. Export Path: nasv.intranet.harmonson.net:/mnt/r10vol/data
1. Select "Custom Connection Parameters"
1. NFS Version: V4
1. Select "OK" button

![newdomaindata](https://cloud.githubusercontent.com/assets/7966126/14303347/bb2ba9d8-fb5e-11e5-9a3b-0aa8d644c105.jpg)

###ISO Storage Domain
The ISO Storage domain is used to store installation ISO files.

1. Select "New Domain" button
1. Data Center: Default
1. Domain Function: ISO
1. Storage Type: NFS
1. Use Host: hosted_engine_1 (or _2)
1. Name: isodom
1. Description: Data Storage Domain
1. Export Path: nasv.intranet.harmonson.net:/mnt/r10vol/iso
1. Select "Custom Connection Parameters"
1. NFS Version: V4
1. Select "OK" button

![newdomainiso](https://cloud.githubusercontent.com/assets/7966126/14303353/c70aac2c-fb5e-11e5-9b5d-436b0151735b.jpg)

A summary of storage domains can be viewed anywhere you see a Storage tab or by selecting Storage under any cluster. Note the "hosted_storage" domain. It is the domain we specified during the `--deploy` and where the oVirt Engine Appliance is installed. I choose to separate it from other virtual machines.

![storagesummary](https://cloud.githubusercontent.com/assets/7966126/14303357/ce0491d2-fb5e-11e5-8126-c10b3be32a42.jpg)

##Network


##Next
Next article in the series is [x](x).