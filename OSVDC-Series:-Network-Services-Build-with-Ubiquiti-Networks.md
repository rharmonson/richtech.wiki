#[DRAFT]OSVDC Series: Network Services Build with Ubiquiti Networks

Article 5 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
February 27, 2016

**Series authoring in-progess**

Return for updates!

***

Ubiquiti Networks refers to their switche models as EdgeSwitch, router models as EdgeRouter, and network operating system as EdgeMAX. I will start with the router, but it is not required. Having Internet access early saves me time.

##EdgeRouter

Before beginning, obtain the Quick Start Guide and current firmware from here:

https://www.ubnt.com/download/edgemax

The firmware is under the section "Firmware" and the Quick Start Guide is found under "Documentation." Note there is an unobtrusive button "See More Documents" at the bottom of the page.

After downloading the firmware, power-on the EdgeRouter without any connected devices. Once boot is completed, connect a workstation to eth0 port. Configure the workstation's interface as:

* IP address: 192.168.1.10
* Subnet mask: 255.255.255.0
* Gateway: 192.168.1.1 (optional)

Next, open a browser to 192.168.1.1 and enter the credentials

* user: ubnt
* password: ubnt

###Firmware Upgrade

After login, note the version of the installed firmware shown in the upper-left corner next to the EdgeMAX logo. Assuming you don't have the most current firmware:

1. Select the "System" tab or button found in the lower-left corner
1. Scroll towards the bottom to "Upgrade System Image"
1. Select "Upload a file"
1. Browse to the location you saved the firmware file
1. Wait, briefly, for the file to upload
1. Select reboot when prompted
1. login and verify the firmware version

###Wizard

To create a base configuration, lets use the Wizard. Select the Wizards tab found in the upper-right corner. Then select either "WAN+2LAN" or "WAN+2LAN2." I will be using the latter.

1. Open a browser to 192.168.1.1 and enter credentials
1. Internet port (eth0): accept the defaults
1. LAN port (eth1): interface will be the next hope from the cluster's EdgeSwitch. My settings are  192.168.102.254/255.255.255.252
1. Secondary LAN port (eth2): interface will be for an existing access. My settings are 192.168.22.254/255.255.255.0 with DHCP enabled
1. User setup: advise creating a new admin user. It will replace user ubnt.
1. Select "Apply"
1. Read the dialogue and select "Apply Changes"
1. Select "Reboot"
1. Select "Yes, I'm sure"
1. Move the workstation Ethernet cable to eth2
1. Update the workstation interface to use DHCP

###Basic Settings

1. Connected to interface eth2 and using DHCP
1. Open a browser to 192.168.22.254 and enter credentials
1. Select the "System" tab or button found in the lower-left corner
1. Update Host "Name," "Doman Name," "Time Zone," and "Name Server"
1. Scroll down and select "Save" button found in the lower left corner 
1. Done!

###Backup Configuration

1. Open a browser to 192.168.22.254 and enter credentials
1. Select the "System" tab or button found in the lower-left corner
1. Back up config: select Download button
1. Backup done!

##EdgeSwitch

Before beginning, obtain the Quick Start Guide and current firmware from here:

https://www.ubnt.com/download/edgemax

The firmware is under the section "Firmware" and the Quick Start Guide is found under "Documentation." Note there is an unobtrusive button "See More Documents" at the bottom of the page.

After downloading the firmware, power-on the EdgeRouter without any connected devices. Once boot is completed, connect a workstation to eth0 port. Configure the workstation's interface as:

* IP address: 192.168.1.10
* Subnet mask: 255.255.255.0
* Gateway: 192.168.1.1 (optional)

Next, open a browser to 192.168.1.2 and enter the credentials

* user: ubnt
* password: ubnt

###Firmware Upgrade

After login, note the version of the installed firmware show in the upper-left corner next to the EdgeMAX logo. Assuming you don't have the most current firmware:

1. Select the "System" tab or button found in the upper-right corner
1. Select "Firmware"
1. Select "Configuration and Upgrade"
1. Select the icon with the up-arrow next to the inactive image within the "Firmware Upgrade" dialogue window
1. Select "Browse" and locate the firmware file ending in 'stk'
1. Select "Begin Transfer"
1. Wait for transfer to complete for exiting dialogue or browser will stop the process. It takes a while but you will see the status change to "Transfer completed"
1. Select "Close" within the "Firmware Upgrade" dialoge window
1. Under "Images" note the "Next Active" and select the radio button for the new firmware version
1. Select "Submit" button
1. Select the "Status" tab and verify "Next Active" shows the firmware version you installed
1. Select "System" tab, "Utilities," then "Restart Switch"
1. Select "Restart"
1. Select "OK" to begin restart
1. login and verify the firmware version

## Settings


##Next
Next article in the series is [Storage Host Build with FreeNAS 9.3](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Storage-Host-Build-with-FreeNAS-9.3). 