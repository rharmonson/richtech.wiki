#[DRAFT]OSVDC Series: Compute and Management Host Builds with oVirt 3.6
Article 7 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
March 17, 2016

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

During installation, specify the following:

1. Host name: node1.yourdomain.local
1. Configure the management interface IPv4 Settings: IP 192.168.101.11, mask 24, gateway 192.168.101.254, DNS 8.8.8.8
1. Toggle network interface from Off to On
1. Set your timezone
1. Enable/disable security profile

The above settings can be set or modified after OS installation. After installation and reboot, execute "yum update" and reboot, again, before proceeding.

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

After installation and updating the base operating system, we have a number of tasks to complete prior to installing and configuring oVirt. To be blunt, oVirt's prerequisite are not clear nor concise. Documentation from the oVirt project, oVirt mailing lists, oVirt's developers, and third parties are often vague and ambiguous. They contradict each other! Essentially, I am sharing what I did, but in no way am I purporting that it is the 'one' or the 'right' way. For example, I kill a bunch of really useful security features which I personally find offensive. My suggestion is to get the cluster up and running, document your implementation, then re-enable the security services and test. Not ideal and time consuming, but necessary. oVirt has matured immensely over the last few years and it is my hope its documentation will mature as well.

<del>**Storage Interface**

Prior to disabling NetworkManager we are going to use the 'nmtui' to configure the storage interface. If you already disabled NetworkManager, you can edit the appropriate file directly which is found in /etc/sysconfig/network-scripts.

1. Execute nmtui
1. Select "Edit a connection"
1. Select the interface. Mine is enp1s0f4
1. Select "Show" for IPv4 Configuration
1. Select and change from "Automatic" to "Manual"
1. Addresses: 192.168.111.2/30
1. Never use this network for the default route: X
1. Select "OK"
1. Execute nmtui
1. Select the interface
1. Select "Activate"
1. Select "Quit"

Review the result by execute "cat /etc/sysconfig/network-scripts/ifcfg-enp1s0f4 <-- or your NIC label. Ping the next hop, 192.168.111.1, to verify its working.</del>

**Firewall: Disable**

1. # systemctl stop firewalld
1. # systemctl disable firewalld 

**NetworkManager: Disable**

1. # systemctl stop NetworkManager
1. # systemctl mask NetworkManager

**SELinux: Disable**

1. # cp /etc/selinux/config /etc/selinux/config.bak
1. # sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config

Disable until reboot

1. # setenforce 0

##oVirt 3.6

Before beginning, you may want to take out some time to review the section below titled <i>References</i>. It is not a requirement, but may be useful to bookmark them for reading later.

###oVirt Repository

Execute the following to install the oVirt Yum Repo

1. # yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm
1. #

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
