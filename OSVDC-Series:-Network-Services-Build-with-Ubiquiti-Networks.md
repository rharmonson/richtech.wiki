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
* Gateway: 192.168.1.1

Next, open a browser to 192.168.1.1 and enter the credentials:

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

***
**Note:**

The EdgeSwitch LED is blue when restarting. After completion, the LED turns white and you may login.
***

###Wizard

To create a base configuration, lets use the Wizard. Select the Wizards tab found in the upper-right corner. Then select either "WAN+2LAN" or "WAN+2LAN2." I will be using the latter.

1. Open a browser to 192.168.1.1 and enter credentials
1. Internet port (eth0): accept the defaults
1. LAN port (eth1): interface will be the next hope from the cluster's EdgeSwitch. My settings are  192.168.69.1/255.255.255.252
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

After downloading the firmware, power-on the EdgeSwitch without any connected devices. Once boot is completed, connect a workstation to eth0 port. Configure the workstation's interface as:

* IP address: 192.168.1.10
* Subnet mask: 255.255.255.0

Next, open a browser to 192.168.1.2 and enter the credentials:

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

###Create Admin User

1. Select "System" tab
1. Select "Users"
1. Select "Add" button
1. Specify user name, password, and read/write access level.
1. Select "Submit"
1. Select "Log Out" upper-right corner and login with the new account.
1. Select "System" tab
1. Select "Users"
1. Select the default user "ubnt" and either "Remove" or "Edit" to update password.
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

###System Connectivity

**HTTPS**

1. Select "System" tab
1. Select "Management Access"
1. Select "HTTPS"
1. Note for "Certificate Status" the value is "Absent"
1. Selecting the cog button result with prompt "Do you want to generate the certificate?"
1. Select "OK" to create a self-signed certificate
1. After a brief wait, the "Certificate Status" will change to "Present"
1. Update "HTTPS Admin Mode" from Disable to Enable
1. Select "Submit"

**SSH**
Assumption is you will be using SSH to manage the switch.

1. Select "System" tab
1. Select "Management Access"
1. Select "SSH"
1. Remove check mark from SSH Version 1. 
1. Select the cog button to generate both RSA and DSA keys
1. Wait briefly for both to display status "Present"
1. Update "SSH Admin Mode" from Disable to Enable
1. Select "Submit"

**System Connectivity**

1. Select "System" tab
1. Select "Disable" for Telnet
1. Verify or select "Enable" for Secure HTTP
1. Verify or select "Enable" for Secure Shell
1. Select "Submit" button
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

**(Optional)**

1. Select "Basic" tab
1. Select "Restart switch"
1. Select "Restart"
1. Select "OK"
1. After restart, login to the switch via HTTPS to SSH to validate operation

###System IPv4

1. Select "System" tab
1. Select "Connectivity"
1. Select "IPv4" tab
1. Network Configuration Protocol: "None"
1. IP Address: 192.168.101.254
1. Subnet Mask: 255.255.255.0
1. Select "Submit" button
1. Update workstation interface as show below
1. Change browser IP address from 192.168.1.2 to 192.168.101.254 and login to continue
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

**Workstation Interface**

* IP address: 192.168.101.100
* Subnet mask: 255.255.255.0
* Gateway: 192.168.101.254

###Switch Host Name

1. Select "System" tab
1. Select "Summary"
1. Select "Description" tab
1. Update "System Name"
1. Select "Submit" button
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

###Enable Routing (Layer 3 Switch)

1. Select "Routing" tab
1. Select "IP"
1. Select "Interface Configuration"
1. Interface: 0/24
1. Routing mode: Enable
1. IP Address Configuration Method: Manual
1. IP Address: 192.168.69.2
1. Subnet Mask: 255.255.255.252
1. Select "Submit" button
1. Select "Configuration" tab
1. Routing Mode: "Enable"
1. Global Default Gateway: 192.168.69.1
1. Select "Submit" button
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

###VLANs

##Next
Next article in the series is [Storage Host Build with FreeNAS 9.3](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Storage-Host-Build-with-FreeNAS-9.3). 