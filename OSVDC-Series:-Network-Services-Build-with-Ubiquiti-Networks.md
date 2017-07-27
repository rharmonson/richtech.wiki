# OSVDC Series: Network Services Build with Ubiquiti Networks

Revised: April 18, 2016

Article 5 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

![Network Service with Ubiquiti Networks](https://cloud.githubusercontent.com/assets/7966126/13675962/b670b81e-e698-11e5-9e79-879b55500136.jpg)

## EdgeSwitch

Before beginning, obtain the Quick Start Guide, Administrator Manual, and current firmware from here:

https://www.ubnt.com/download/edgemax

The firmware is under the section "Firmware" and the Guide and Manual are found under "Documentation." Note there is an unobtrusive button "See More Documents" at the bottom of the page.

After downloading the firmware, power-on the EdgeSwitch without any connected devices. Once boot is completed, connect a workstation to eth0 port. Configure the workstation's interface as:

* IP address: 192.168.1.100
* Subnet mask: 255.255.255.0

Next, open a browser to 192.168.1.2 and enter the credentials:

* user: ubnt
* password: ubnt

### Firmware Upgrade

After login, note the version of the installed firmware show in the upper-left corner next to the EdgeMAX logo. Assuming you don't have the most current firmware:

1. Select the "System" tab or button found in the upper-right corner
1. Select "Firmware"
1. Select "Configuration and Upgrade"
1. Select the icon with the up-arrow next to the inactive image within the "Firmware Upgrade" dialogue window
1. Select "Browse" and locate the firmware file ending in 'stk'
1. Select "Begin Transfer"
1. Wait for transfer to complete for exiting dialogue or browser will stop the process. It takes a while but you will see the status change to "Transfer completed"
1. Select "Close" within the "Firmware Upgrade" dialogue window
1. Under "Images" note the "Next Active" and select the radio button for the new firmware version
1. Select "Submit" button
1. Select the "Status" tab and verify "Next Active" shows the firmware version you installed
1. Select "System" tab, "Utilities," then "Restart Switch"
1. Select "Restart"
1. Select "OK" to begin restart
1. login and verify the firmware version

### Create Admin User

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

### System Connectivity

**HTTPS**

1. Select "System" tab
1. Select "Management Access"
1. Select "HTTPS" tab
1. Update the "HTTP Session Soft Time Out (Minutes)" to 15 minutes.
1. Note for "Certificate Status" the value is "Absent"
1. Selecting the cog button result with prompt "Do you want to generate the certificate?"
1. Select "OK" to create a self-signed certificate
1. After a brief wait, the "Certificate Status" will change to "Present"
1. Update "HTTPS Admin Mode" from Disable to Enable
1. Select "Submit"
1. Note that there may be a brief pause, less than ten seconds, where HTTP is not responsive.

**SSH**

Assumption is you will be using SSH to manage the switch.

1. Select "System" tab
1. Select "Management Access"
1. Select "SSH" tab
1. Remove check mark from SSH Version 1. 
1. Update the "HTTP Session Soft Time Out (Minutes)" to 15 minutes.
1. Select the cog button to generate both RSA and DSA keys
1. Wait briefly for both to display status "Present"
1. Update "SSH Admin Mode" from Disable to Enable
1. Select "Submit"

**Telnet**

1. Select "System" tab
1. Select "Management Access"
1. Select "Telnet" tab
1. Update "Admin Mode" from Enable to Disable
1. Select "Submit"

**System Connectivity**

1. Select "System" tab
1. Select "Disable" for "HTTP Admin Mode"
1. Verify or select "Disable" for "Telnet Server Admin Mode"
1. Verify or select "Enable" for "HTTPS Admin Mode"
1. Verify or select "Enable" for "SSH Admin Mode"
1. Select "Submit" button
1. Select "Save Configuration" in the upper-right corner
1. Wait ten seconds, then
1. Update the browser from HTTP to HTTPS and login using the new credentials you created

### System IPv4

1. Select "System" tab
1. Select "Connectivity"
1. Select "IPv4" tab
1. Network Configuration Protocol: "None"
1. IP Address: 192.168.11.254
1. Subnet Mask: 255.255.255.0
1. Select "Submit" button
1. Update workstation interface as show below
1. Change browser IP address from 192.168.1.2 to 192.168.11.254 and login to continue
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

**Workstation Interface**

* IP address: 192.168.11.100
* Subnet mask: 255.255.255.0
* Gateway: 192.168.11.254

### Switch Host Name

1. Select "System" tab
1. Select "Summary"
1. Select "Description" tab
1. Update "System Name" to *whatever*
1. Select "Submit" button
1. Select "Save Configuration" in the upper-right corner
1. Select "Save" button
1. Select "OK"
1. Select "Close"

### VLAN Wizard

**Create VLANs**

1. Select "Switching" tab
1. Select "VLAN"
1. Select "Wizard"
1. Note the field next to the "Add" button
1. Enter 101 and select "Add"
1. Repeat for VLANs 121, 131, 201, and 211
1. Update the VLAN "Name" or use the default values
1. Select "Submit" button

**Assign VLANs**

1. For "default" select "E" (exclude) for ports 2 through and including 10 and ports 13 through and including 16
1. For "VLAN0101" select "U" (untagged) for ports 2 through and including 10 and "T" (tagged) for ports 13 through and including 16
1. For "VLAN0121" select "T" (tagged) for ports 13 through and including 16
1. For "VLAN0131" select "T" (tagged) for ports 13 through and including 16
1. For "VLAN0201" select "T" (tagged) for ports 13 through and including 16
1. For "VLAN0211" select "T" (tagged) for ports 13 through and including 16
1. Select "Submit" button

Results with

![VLAN Wizard](https://cloud.githubusercontent.com/assets/7966126/13706890/f36c8a36-e75b-11e5-86c1-fdfb52b428a6.jpg)

***
**Note**

To review or *see* the port and VLAN settings made using the "Wizard", select Switching > VLAN > Port Configuration to review.
***

### VLAN Routing

To avoid hair-pinning trusted traffic to a router interface, enable trusted VLANs for routing on the EdgeSwitch. Untrusted VLANS will be forwarded and filtered by the EdgeRouter.

Trusted VLANs are 101, 121, and 131 and untrusted VLANs are 201 and 211.

1. Select "Switching" tab
1. Select "VLAN"
1. Select "Status"
1. Select "VLAN ID" 101
1. Select "Edit"
1. VLAN Routing: Enable
1. Select "Submit"
1. Repeat the steps above for VLANs 121 and 131
1. Done

### PVID

1. Select "Switching" tab
1. Select "VLAN"
1. Select "Port Summary" tab
1. Select ports 0/2 to 0/10
1. Select "Edit" button
1. Port VLAN ID: 101
1. Select "Submit" button

In addition, you may want to limit frames to tagged frames.

1. Select ports 0/13 to 0/16
1. Select "Edit" button
1. Acceptable Frame Type: Only Tagged
1. Select "Submit" button

## Access VLAN ID

1. Select "Switching" tab
1. Select "VLAN"
1. Select "Switchport Summary"
1. Select interface 0/2 through 0/10
1. Select "Access"
1. Access VLAN ID: 101
1. Select "Submit"

## Routing IP Interface

Assign interface for connection to EdgeRouter

1. Select "Routing"
1. Select "IP"
1. Select "Interface Configuration"
1. Interface: 0/1
1. Routing Mode: Enable
1. IP Address Configuration Method: Manual
1. IP Address: 192.168.69.2
1. Subnet Mask: 255.255.255.252
1. Select "Submit"

## VLAN Routing IP Interfaces

1. Select "Routing"
1. Select "IP"
1. Select "Interface Configuration"
1. Interface: VLAN-101
1. Routing Mode: Enable
1. IP Address Configuration Method: Manual
1. IP Address: 192.168.101.254
1. Subnet Mask: 255.255.255.0
1. Select "Submit"
1. Complete the above steps for VLAN-121 using 192.168.121.254/255.255.255.0
1. Complete the above steps for VLAN-131 using 192.168.131.254/255.255.255.0

## Set Routing Mode

1. Select "Routing"
1. Select "IP"
1. Select "Configuration"
1. Routing Mode: Enable
1. Select "Submit"

![VLAN Routes](https://cloud.githubusercontent.com/assets/7966126/13660705/580f90f8-e641-11e5-9c9d-80449954de45.jpg)

### Test VLAN Routing

**Test #1**

Test untagged connection on VLAN 101 for ports 2 - 10

1. Connect workstation to any port between 2 and 10
1. Update network interface to use IP address/subnet mask, 192.168.101.100/255.255.255.0 and gateway 192.168.101.254
1. From the cmd prompt or bash shell, ping 192.168.101.254
1. Success!
1. From the cmd prompt or bash shell, ping 192.168.69.2
1. Expected outcome is success

***
**Warning**

Before proceeding, connect a device to one of the ports 13 - 16. Otherwise, the VLAN interface (gateway) will be "inactive" and attempts to ping x.x.x.254 will fail. You can review the current status of interfaces using Routing > IP > Interface Summary.
***

**Test #2**

Test tagged connection on VLAN 101 for ports 2 - 10

1. Update the network interface to tag using vlan "101" 
1. From the cmd prompt or bash shell, ping 192.168.101.254
1. Success!
1. From the cmd prompt or bash shell, ping 192.168.69.2
1. Expected outcome is success

***
**Note**

VLAN tagging on a workstation interface is generally supported by current network interface cards. Configuration will differ based on the operating system. For Linux use the interface configuration file that may be found /etc/sysconfig/network-scripts. For Windows select "Network and Internet" within the "Control Panel," properties for the connection, select "Configure" for the device, "Advanced" tab, then update the value for "VLAN" from 0 to 101.
***


**Test #3**

Test tagged connection on VLAN 101 for ports 13 - 16

1. Connect workstation to any port between 13 and 16
1. Repeat **Test #2**
1. Expected outcome is success

**Test #4**

Test untagged connection on VLAN 101 for ports 13 - 16

1. Update workstation interface to not use VLAN tagging.
1. Repeat **Test #1**
1. Expected outcome is failure

**Test #5**

Test tagged connection on VLAN 121 for ports 13 - 16

1. Update network interface to use IP address/subnet mask, 192.168.121.100/255.255.255.0, gateway 192.168.121.254, and VLAN tag 121
1. From the cmd prompt or bash shell, ping 192.168.121.254
1. From the cmd prompt or bash shell, ping 192.168.101.254
1. From the cmd prompt or bash shell, ping 192.168.131.254
1. Success!
1. From the cmd prompt or bash shell, ping 192.168.69.2
1. Expected outcome is success
1. Repeat test for VLAN 131 using IP address/subnet mask, 192.168.131.100/255.255.255.0, gateway 192.168.131.254, and VLAN tag 131

***
**Note**

VLANs 201 and 211 will fail until interfaces are created on the EdgeRouter.
***

Results with

![ping test](https://cloud.githubusercontent.com/assets/7966126/13660746/a6db3f3e-e641-11e5-80da-01bfd9d7b906.jpg)

### Default Route

In preparation for configuring the EdgeRouter, create a default route for the EdgeSwitch to the EdgeRouter.

1. Select "Routing" tab
1. Select "Router"
1. Select "Configured Routes" tab
1. Select "Add" button
1. Route Type: Default
1. Next Hop IP Address: 192.168.69.1
1. Select "Submit" button

### Port Channeling (LAG)

The process to create a LAG for use with the Storage host and Compute hosts is a three step process.

**Step 1**

1. Select "Basic" tab
1. Select "Port Summary"
1. Check-mark the ports to participate in LAGs; ports 0/5-0/10 & 0/13-0/16
1. Select "Edit" button
1. Verify the port is enabled for "Admin Mode" and "LACP Mode"
1. Update and select "Submit" button or "Cancel if no changes are required

![netsvcs-ports-5_10](https://cloud.githubusercontent.com/assets/7966126/14629059/5adfba6a-05b8-11e6-9c7a-71609cfd7210.jpg)

![netsvcs-ports-13_16](https://cloud.githubusercontent.com/assets/7966126/14629063/5cfe4bf4-05b8-11e6-96b5-a64cb10b2768.jpg)

**Step 2**

1. Under the "Basic" tab, select "Port Channel (LAG)" tab
1. Select an unused interface; 3/1
1. Select "Edit" button
1. Port Channel Name: mgmt-storage
1. Admin Mode: Enable
1. STP Mode: Enable
1. Static Mode: Disable
1. Link Trap: Disable
1. Load Balance: Source/Destination MAC, VLAN, Ethertype, Incoming Port
1. Members: 0/5 & 0/6
1. Select "Submit" button

Repeat the steps above to create:
* 3/2, mgmt-node1, 0/7 & 0/8
* 3/3, mgmt-node2, 0/9 & 0/10
* 3/4, vm-node1, 0/13 & 0/14
* 3/5, vm-node2, 0/15 & 0/16

![netsvcs-portchannel_lag](https://cloud.githubusercontent.com/assets/7966126/14629038/2ad4225c-05b8-11e6-97a9-9cab207d0c7d.jpg)

**Step 3**

1. Under the "Basic" tab, select "VLAN" tab
1. For VLAN 1, "E"clude for port channels 3/1 through and including 3/5 on the far right
1. For VLAN 101, select "U"ntagged for port channels 3/1, 3/2, and 3/3
1. For VLANs 121, 131, 201, and 211, select "T"agged for port channels 3/4 and 3/5
1. Select "Submit" button

![netsvs-vlans_lags](https://cloud.githubusercontent.com/assets/7966126/14629078/79b868e2-05b8-11e6-9c05-bb026e3e46c1.jpg)

Testing the LAG interfaces will wait until creation of the first virtual machine.

### Save Configuration

1. Select "Save Configuration"
1. Select "Save"
1. Select "OK"
1. Select "Close"

### Backup aka "Transfer"

Advisable to export the configuration as a restore point.

1. Select "System" tab
1. Select "Utilities"
1. Select "Transfer"
1. Select "Startup Configuration"
1. Select "Begin Transfer"
1. Specify save location then select "Close"

## EdgeRouter

Before beginning, obtain the Quick Start Guide and current firmware from here:

https://www.ubnt.com/download/edgemax

The firmware is under the section "Firmware" and the Quick Start Guide is found under "Documentation." Note there is an unobtrusive button "See More Documents" at the bottom of the page.

After downloading the firmware, power-on the EdgeRouter without any connected devices. Once boot is completed, connect a workstation to eth0 port. Configure the workstation's interface as:

* IP address: 192.168.1.100
* Subnet mask: 255.255.255.0
* Gateway: 192.168.1.1

Next, open a browser to 192.168.1.1 and enter the credentials:

* user: ubnt
* password: ubnt

### Firmware Upgrade

After login, note the version of the installed firmware shown in the upper-left corner next to the EdgeMAX logo. Assuming you don't have the most current firmware:

1. Select the "System" tab or button found in the lower-left corner
1. Scroll towards the bottom to "Upgrade System Image"
1. Select "Upload a file"
1. Browse to the location you saved the firmware file
1. Wait, briefly, for the file to upload
1. Select reboot when prompted
1. login and verify the firmware version

### Wizard

To create a base configuration, lets use the Wizard. Select the Wizards tab found in the upper-right corner. Then select either "WAN+2LAN" or "WAN+2LAN2." I will be using the latter.

1. Open a browser to 192.168.1.1 and enter credentials
1. Internet port (eth0): accept the defaults
1. LAN port (eth1): interface will be the next hope from the cluster's EdgeSwitch. My settings are  192.168.69.1/255.255.255.252
1. Secondary LAN port (eth2): interface will be for an existing access switch. My settings are 192.168.22.254/255.255.255.0 with DHCP enabled
1. User setup: advise creating a new admin user. It will replace user ubnt.
1. Select "Apply"
1. Read the dialogue and select "Apply Changes"
1. Select "Reboot"
1. Select "Yes, I'm sure"
1. Move the workstation Ethernet cable to eth2
1. Update the workstation interface to use DHCP

### Basic Settings

1. Connected to interface eth2 and using DHCP
1. Open a browser to 192.168.22.254 and enter credentials
1. Select the "System" tab or button found in the lower-left corner
1. Update Host "Name," "Doman Name," "Time Zone," and "Name Server"
1. Scroll down and select "Save" button found in the lower left corner 

### DMZ VLAN Interfaces

1. Select "Dashboard" tab
1. Select "Add Interface" button
1. Select "Add VLAN"
1. VLAN ID: 201
1. Interface: eth1
1. Description: dmz1
1. Address: 192.168.201.254/24
1. Select "Save"
1. Note the creation of eth1.201
1. Select "Add VLAN"
1. VLAN ID: 211
1. Interface: eth1
1. Description: dmz2
1. Address: 192.168.211.254/24
1. Select "Save"
1. Note the creation of eth1.211

### Static Routes
Create static routes for the EdgeSwitch VLAN gateways.

1. Select "Routing" tab
1. Select "Add Static Route" button
1. Select Route Type: Gateway
1. Destination network: 192.168.101.0/24
1. Next hop address: 192.168.69.2
1. Select "Save" button
1. Repeat the above for 192.168.121.0/24 and 192.168.131.0/24 with next hop 192.168.69.2.

Results with

![routes](https://cloud.githubusercontent.com/assets/7966126/13675915/8b94af1a-e698-11e5-8f55-cc115f8cf4d7.jpg)

### Backup Configuration

1. Select the "System" tab or button found in the lower-left corner
1. Back up config: select Download button
1. Backup done!

## Testing
Before testing, connect a cable from EdgeSwitch interface 1 to EdgeRouter interface 1. Next, I would recommend using a combination of the EdgeSwitch ping utility found at System > Utilities > Ping, the EdgeRouter's "Toolbox" found in the upper-right corner, and a workstation to test tagged and untagged traffic. One interesting characteristic of EdgeSwitch's is that pinging a VLAN interface, i.e. 4/0, will result in higher latency than crossing the interface to another VLAN. Here is an excerpt from one of my posts on the Ubiquiti's forums.

> All traffic sent to a VLAN interface, e.g. 4/0, suffers a performance penalty for it is using CPU versus an ASIC due to being categorized as "management traffic." This is by design. This can be verified using ping or hping for listening ports on interface 4/0 which will result with 1+ ms times.
>
>However, pinging another host through 4/0 will not be categorized as management traffic and will use the ASIC, thus does not suffer a performance penalty. Again, use ping or hping to verify.

Remember! On the EdgeSwitch, VLAN interfaces 4/0, 4/1, and 4/2 will not be active or in an up state until you connect to a physical port that uses the interface.

## Next
Next article in the series is [Storage Host Build with FreeNAS 9.3](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Storage-Host-Build-with-FreeNAS-9.3). 