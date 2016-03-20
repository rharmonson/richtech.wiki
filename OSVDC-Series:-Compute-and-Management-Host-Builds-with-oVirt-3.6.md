#[DRAFT]OSVDC Series: Compute and Management Host Builds with oVirt 3.6
Article 7 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
March 20, 2016

**Series authoring in-progess**

Return for updates!

***

##Prerequisites
An internet connection and connectivity from a workstation to the Compute host is necessary to complete the steps in this article.

##Assemble Hardware

If you have no or little experience in assembling computer components, please review the following for help. Youtube is an excellent resource, too. Prevention of ESD is *very* important!

* [ElectroStatic Discharge](http://www.computerhope.com/esd.htm)
* [Lifehacker's How to Build a Computer](http://lifehacker.com/5827491/how-to-build-a-computer-from-scratch-lesson-3-building-the-computer)

##Update System Board BIOS (firmware)

Per Supermicro's website, flashing or upgrading the system board voids the warranty! If you do not have the most current BIOS, download the BIOS update here:

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SLL_-F.cfm

* Select "Update Your BIOS"

After download, open the archive and read and follow the instructions carefully.

##Update "BMC/IPMI Firmware"

Update the BMC/IPMI firmware if you do not have the current by downloading the archive from here:

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SLL_-F.cfm

* Select "BMC/IPMI Firmware"

After download, open the archive and read and follow the instructions carefully.

While you are waiting for the firmware to be updated, consider reading [Best Practices BMC Security](http://www.supermicro.com/products/nfo/files/IPMI/Best_Practices_BMC_Security.pdf).

##Burn-in

It is a good idea to leave the assembled system running for a day or two to burn-in. You can, also, use software to stress test the system but I have not found a suitable solution that does not require installing an operating system first. At a later date I may explore [Phoronix Test Suite](http://www.phoronix-test-suite.com/). It looks to have potential.


##Obtain CentOS

I am using Centos 7 build 1511 which is equivalent to RHEL 7.2. The most current release and checksums can be found here:

https://www.centos.org/download/

Release 1511 at this time is here:

http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1511.iso

Documentation and help are found on CentOS wiki and forums:

**Wiki**

https://wiki.centos.org/

**Forum**

https://www.centos.org/forums/

##Install & Update CentOS

Please use my guide found at the URL below for the initial installation and configuration of CentOS 7. Note the setup of the EPEL repository in the guide is not a prerequisite and can be disregarded.

https://github.com/rharmonson/richtech/wiki/CentOS-7-Minimal-x86_64-Base-Installation-Guide

You can install CentOS using a CD, USB flash drive, or Supermicro's [BMC/IPMI](ftp://ftp.supermicro.com/CDR-0010_2.10_IPMI_Server_Managment/Manuals/Installation_20.pdf). I will be using IPMI.

###BMC/IPMI

Using the Intelligent Platform Management Interface (IPMI) is not the easiest nor fastest method to install an operating system. However, once it is setup and working, IPMI, provides out-of-band management via redirected consoles (KVM) and devices even when the operating system faults or services like SSH or RDP are unavailable.

Configure IPMI using BIOS:

1. Connect an ethernet cable to the dedicated network interface
1. Power-on or reboot the system
1. Select the DEL key at the Supermicro splash screen to enter the system BIOS
1. Select the "IPMI" menu
1. Select "BMC Network Configuration"
1. Select "Update IPMI LAN Configuration" to toggle No to Yes
1. Enter the IP address 192.168.101.2
1. Enter the subnet mask 255.255.255.0
1. Enter the default gateway 192.168.101.254
1. Select F4 to save and reboot

***
*IPMI User Manual*

ftp://ftp.supermicro.com/utility/IPMIView/IPMIView20.pdf
***

Using IPMI's Remote Control requires the use of a share to mount an installation ISO.

To complete an operating system installation using IPMI:

1. Login to IPMI; https://ip_address, e.g. 192.168.101.2, using user ADMIN, password ADMIN. Case sensitive!
1. Mount installation image; select "Virtual Media," "CD-ROM Image" and specify host, path to image, credentials, then click "Mount" (See Example below)
1. Open remote control; select "Remote Control," "Console Redirection", then "Launch Console" (Java)
1. Restart server; select "Remote Control," "Power Control," then "Power Cycle Server"
1. At the Supermicro splash screen, select F11 to display boot device menu"
1. Select virtual CDROM (ATEN Virtual CDROM YS0J)
1. Install operating system
1. Umount installation image; select "Virtual Media," "CD-ROM Image," then click "Unmount"
1. Complete!

***
*Virtual Media Example*

Assumption: You are using a windows workstation. If so, you are not permitted to browse to an ISO on the local file system but must use a CIFS or SMB share. Odd. Using windows, you can simply select a folder, right mouse click, and select "Share with." In the example below, I am using a CIFS share that permits guest read access. Otherwise, you will need to provide user credentials with the appropriate access.

* Share host: 192.168.22.10
* Path to image: \cifsshare\instmedia\isos\centos\7\1511\centos7min-1511.iso
* User: guest
* Password: (blank)

***
*Security Consideration*

Access to BMC/IPMI like all privileged services should be carefully restricted. Firewall dependencies and best practices per Supermicro for BMC/IPMI are found here:

http://www.supermicro.com/products/nfo/files/IPMI/Best_Practices_BMC_Security.pdf
***

##CentOS Configuration

After installation and updating the base operating system, we have a number of tasks to complete prior to installing and configuring oVirt. 

###Networking

We have several options in creating redundant network connections. My observation is the use of "bonds" is the prevalent implementation with oVirt & oVirt Engine supports managing bonds. In reviewing bond and team functionality and performance, teaming is the winner. Besides, I like challenges.

I will be using Network Manager for teaming configuration. As such, we need to install the team plugin.

```
# yum install NetworkManager-team
```

Results with jansson, libnl3-cli, libteam, and teamd package dependencies.

***
**Error!**

"Could not activate connection: NetworkManager plugin for 'team' unavailable"

When using nmtui, the above error results when attempting to "activate" a team interface if "NetworkManager-team" package was not installed.
***

**Management Team**

Our primary concern for oVirt management interfaces is high-availability. In addition, it will be the default gateway for the host, so we will need to specify IPv4 options.

Team interface: mgmt
Team: team-mgmt (you can specify using con-name)
Interfaces: enp6s0f0 & inp6s0f1
Team-slave: team-mgmt-port1
Team-slave: team-mgmt-port2

Team

```
# nmcli con show
# nmcli con add type team ifname mgmt
# nmcli con add type team-slave con-name team-mgmt-port1 ifname enp6s0f0 master team-mgmt
# nmcli con add type team-slave con-name team-mgmt-port2 ifname enp6s0f1 master team-mgmt
# nmcli con mod team-mgmt ipv4.addresses 192.168.101.11/24 ipv4.gateway 192.168.101.254 ipv4.dns "8.8.8.8 8.8.4.4" ipv4.dns-search yourdomain.net
# nmcli con mod team-mgmt ipv4.method manual
# nmcli con up team-mgmt
```

For DNS, we are using Google's DNS hosts. Once a DNS host has been created with zones for your domains, update with `nmcli con mod team-mgmt ipv4.dns "192.168.101.92 192.168.101.93".`

Review results using

```
# nmcli con show
# nmcli con show team-mgmt
# nmcli con show team-mgmt | grep team.config
# ip add show mgmt
# teamdctl mgmt state
# teamnl mgmt ports
```

**Storage Team**

Our primary concern with storage networks is high-availability, but capacity is a concern as well. As such, will be using the passive loadbalance runner. In addition, the storage team will be set to never be the default gateway. Please see the "Warning" below before proceeding.

Team interface: stor1
Team: team-stor1 (you can specify using con-name)
Interfaces: enp1s0f4 & inp6s0f1d1
Team-slave: team-stor1-port1
Team-slave: team-stor1-port2

```
# nmcli con show
# nmcli con add type team ifname stor1 config '{"runner": {"name": "loadbalance"}}'
# nmcli con add type team-slave con-name team-stor1-port1 ifname enp1s0f4 master team-stor1
# nmcli con add type team-slave con-name team-stor1-port2 ifname enp1s0f4d1 master team-stor1
# nmcli con mod team-stor1 ipv4.addresses 192.168.111.2/30 ipv4.never-default
# nmcli con mod team-stor1 ipv4.method manual
# nmcli con up team-stor1
```

Review results using

```
# nmcli con show
# nmcli con show team-stor1
# nmcli con show team-stor1 | grep team.config
# ip add show stor1
# teamdctl stor1 state
# teamnl stor1 ports
```

***
**Warning!**

Bonding is not supported using direct connection between hosts. See https://access.redhat.com/solutions/202583 for details. I suspect the same is true with teaming due to both using of 802.3ad which implies the use of a switch supporting 802.3ad. I am accepting the risk that things may go badly with the above storage network configuration.
***

**Team Testing**

Use nmcli or physical disconnects to test. The use of `nmcli dev dis` emulates disconnecting an ethernet cable. Either method works. The process I used was to initiate ping or hping accross the team, use teamdctl to review the state of the team, use nmcli to disconnect an device (interface), review the state, and reconnnect the device.

```
# ping 192.168.101.254
# teamdctl mgmt state
# nmcli dev dis enp6s0f0
# teamdctl mgtm state
# nmcli dev con enps0f0
```

**References**

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Configure_a_Network_Team_Using-the_Command_Line.html
* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Using_the_NetworkManager_Command_Line_Tool_nmcli.html
* https://docs.fedoraproject.org/en-US//Fedora/23/html/Networking_Guide/sec-Configure_a_Network_Team_Using-the_Command_Line.html
* http://vinzlinux.blogspot.com/2014/12/configuring-network-teaming-using-nmcli.html
* http://linoxide.com/linux-command/interface-nics-bonding-linux/

###Firewall

There continue to be problems with firewalld and oVirt unless manually creating ACLs. oVirt auto-creates ACLs with iptables.

```
# systemctl stop firewalld
# systemctl mask firewalld
```

##oVirt 3.6

Before beginning, you may want to take out some time to review the section below titled <i>References</i>. It is not a requirement, but may be useful to bookmark them for later reading.

###oVirt Repository

Execute the following to install the oVirt Yum Repository.

```
# yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm
```

##References

###oVirt References

* http://www.ovirt.org/Architecture
* http://www.ovirt.org/Quick_Start_Guide
* http://www.ovirt.org/Features/Self_Hosted_Engine
* http://www.ovirt.org/Hosted_Engine_Console
* http://community.redhat.com/blog/2014/10/up-and-running-with-ovirt-3-5/
* http://community.redhat.com/blog/2014/11/up-and-running-with-ovirt-3-5-part-two/

###RHEL 7 General Storage Administration Guide

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Storage_Administration_Guide/Red_Hat_Enterprise_Linux-7-Storage_Administration_Guide-en-US.pdf

###RHEL 7 Networking Guide

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Networking_Guide/Red_Hat_Enterprise_Linux-7-Networking_Guide-en-US.pdf

##Next
Next article in the series is [x](x). 
