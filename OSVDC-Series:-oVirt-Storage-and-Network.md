#oVirt Storage and Network

Revised: April 8, 2016

Article 10 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Storage
When creating storage domains, you must create a Data domain, first. You will need at least one Data domain and one ISO domain.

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
1. Export Path: nasv.mydomain.net:/mnt/r10vol/data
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
1. Export Path: nasv.mydomain.net:/mnt/r10vol/iso
1. Select "Custom Connection Parameters"
1. NFS Version: V4
1. Select "OK" button

![newdomainiso](https://cloud.githubusercontent.com/assets/7966126/14303353/c70aac2c-fb5e-11e5-9b5d-436b0151735b.jpg)

A summary of storage domains can be viewed anywhere you see a Storage tab or by selecting Storage under any cluster. Note the "hosted_storage" domain. It is the domain we specified during the `--deploy` and where the oVirt Engine Appliance is installed. I choose to separate it from other virtual machines.

![storagesummary](https://cloud.githubusercontent.com/assets/7966126/14303357/ce0491d2-fb5e-11e5-8126-c10b3be32a42.jpg)

##Network

###Create Networks

1. Connect and authenticate to oVirt
1. Select "Data Centers"
1. Select "Default" or your data center
1. Select "Networks"
1. Select "New" button
1. Data Center: Default
1. Name: infra101
1. Description: Infrastructure Network
1. Network Label: infra101
1. Enable VLAN tagging: 101
1. Note VM network is enabled
1. Select "OK" button

Repeat for sec121, intra131, dmz201, and dmz211.

Result with

![ovirtnetworks](https://cloud.githubusercontent.com/assets/7966126/14372597/eb87d7f2-fcf6-11e5-932a-be93091a4533.jpg)

###Create Network Bonds

***
**Warning!**

When working with the bond used by oVirt Appliance on the Compute host it is running, be careful. As a precaution, configure the bond on the other Computer host. When complete, enter maintenance mode for the Compute Host in use by the appliance to live migrate it then configure bond.
***

1. Connect and authenticate to oVirt
1. Select "Data Centers"
1. Select "Default" or your data center
1. Select "Clusters"
1. Select "Default" or your cluster
1. Select "Hosts"
1. Select "hosted_engine_1"
1. Should default to "Hosts" tab otherwise select "Hosts"
1. Select "Network Interfaces" tab
1. Select "Setup Host Networks" button
1. Right-mouse click "enp6s0f0"
1. Select "Bond enp6s0f0 with" and "enp6s0f1" which creates "bond0"
1. Accept the defaults and select "OK"
1. Right-mouse click "eno1"
1. Select "Bond eno1 with" and "eno2" which creates "bond1"
1. Accept the defaults and select "OK"
1. Select "OK" to save changes or continue to the next section.

###Assign Logical Networks

1. Connect and authenticate to oVirt
1. Select "Data Centers"
1. Select "Default" or your data center
1. Select "Clusters"
1. Select "Default" or your cluster
1. Select "Hosts"
1. Select "hosted_engine_1"
1. Should default to "Hosts" tab otherwise select "Hosts"
1. Select "Network Interfaces" tab
1. Select "Setup Host Networks" button
1. Drag infra101, sec121, intra131, dmz201, and dmz211 to bond1
1. Select "OK" to save changes

Result with

![ovirtnetworksinf](https://cloud.githubusercontent.com/assets/7966126/14372601/f244d3c4-fcf6-11e5-8c1f-4acd55fa4203.jpg)

Repeat the above steps for "hosted_engine_2."

##Next
Next article in the series is [Building oVirt Virtual Machines and Templates](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Building-oVirt-Virtual-Machines-and-Templates).