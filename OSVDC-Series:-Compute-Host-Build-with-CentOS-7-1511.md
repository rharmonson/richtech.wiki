#OSVDC Series: Compute Host Build with CentOS 7 1511

Revised: March 31, 2016

Article 7 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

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

I updated with x10sllp5.424 which results with the BIOS displaying version 3.0 build date 04/24/2015.

##Update "BMC/IPMI Firmware"

Update the BMC/IPMI firmware if you do not have the current by downloading the archive from here:

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SLL_-F.cfm

* Select "BMC/IPMI Firmware"

After download, open the archive and read and follow the instructions carefully.

I updated with SMT_X10_192.bin which results with the BIOS displaying for IPMI version 1.92.

While you are waiting for the firmware to be updated, consider reading [Best Practices BMC Security](http://www.supermicro.com/products/nfo/files/IPMI/Best_Practices_BMC_Security.pdf).

##Update Chelsio

Drivers, ROMs, and documentation can be found at [Chelsio Support website](http://service.chelsio.com/). 

I am using the DOS download version 1.0.0.85, dated 07/07/2015, and with the file name Chelsio-Uboot-1.0.0.85.zip which uses the firmware file t5fw-1.13.32.0.bin. Results with boot ver. 1.0.0.85, firmware ver. 1.13.32.0, and config ver. 1.0.0.85.

Since the flash is more convoluted than most, I am providing the instructions as found in the doc/README.txt file. Please review before flashing to verify nothing has changed.

```
I. Preparing USB flash drive
-----------------------------

This document assumes that you are using an USB flash drive as a storage 
media for the necessary files. Follow the steps below to prepare the drive:

a. Create a DOS bootable USB flash drive.
b. Create a directory "CHELSIO" on USB flash drive.
c. If you haven't done already, download Chelsio-Uboot-x.x.x.xx.zip from Chelsio
   Download Center, service.chelsio.com
d. Unzip the downloaded package and change your working directory to "OptionROM"
   directory. 
e. Copy all the files and place them in the CHELSIO directory created on the USB 
   flash drive.
f. Plug-in the USB flash drive in the system on which the Chelsio CNA is 
   installed.
g. Reboot the system and enter the system BIOS setup.
h. Make the USB flash drive as the primary boot device. 
i. Save the changes and exit.

II. Legacy 
----------

a. Configure the system having Chelsio CNA to boot in Legacy mode. 

b. Once the system boots from the USB flash drive, change your working directory
   to CHELSIO directory:

   C:\>cd CHELSIO

c. Run the following command to list all Chelsio CNAs present in the 
   system. The list displays a unique index for each CNA found.

   C:\CHELSIO>cfut4 -l

d. Delete any previous version of Option ROM flashed onto the CNA:

   C:\CHELSIO>cfut4 -d <idx> -xb 
   
Here, idx is the CNA index found in step (c) 

e. Delete any previous firmware using the following command:

   C:\CHELSIO>cfut4 -d <idx> -xh -xf 
  
f. Delete any previous Option ROM settings:

   C:\CHELSIO>cfut4 -d <idx> -xc

g. Run the following command to flash the appropriate firmware 
   (t5fw-x.xx.xx.x.bin for T5 adapters;t4fw-x.xx.xx.x.bin for T4 adapters). 

   C:\CHELSIO>cfut4 -d <idx> -uf <firmware_file>.bin
   
h. Flash the Option ROM onto the Chelsio CNA using the following command:

   C:\CHELSIO>cfut4 -d <idx> -ub cubt4.bin  

Here, "cubt4.bin" is the unified option ROM image file present in the CHELSIO 
directory.   
 
i. Flash the default boot configuration file.  

   C:\CHELSIO>cfut4 -d <idx> -uc bootcfg

j. Reboot the system for changes to take effect.
```

##Burn-in

It is a good idea to leave the assembled system running for a day or two to burn-in. You can, also, use software to stress test the system but I have not found a suitable solution that does not require installing an operating system first. At a later date I may explore [Phoronix Test Suite](http://www.phoronix-test-suite.com/). It looks to have potential.

##Obtain CentOS

I am using Centos 7 build 1511 which is equivalent to RHEL 7.2. The most current release and checksums can be found here:

https://www.centos.org/download/

Release 1511 at this time is here:

http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1511.iso

Documentation and help are found on CentOS wiki and forums:

**Wiki:** https://wiki.centos.org/

**Forum:** https://www.centos.org/forums/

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

After install and update of the base operating system, we have a number of tasks to complete prior to installation of oVirt.

###Networking

Network interfaces are configured using `nmtui`, `nmcli`, or editing ifcfg files by hand. The use of `nmtui` and `nmcli` requires NetworkManager be enabled and started but `nmtui` is very intuitive and easy to use. Alternatively, use `vi` to edit the files found `/etc/sysconfig/network-scripts/`.

**Management Interface**

My management interfaces are enp6s0f0 (and, later, enp6s0f1). If I configured enp6s0f0 during CentOS installation, it will be configured already. If not, configure using nmtui or by hand. Note the settings `BOOTPROTO=none`, `DEFROUTE=yes`, and `IPV6INIT=no`. Assuming you don't have a DNS host to resolve, specify DNS1=127.0.0.1 for use with `dnsmasq`.

```
[root@node1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-enp6s0f0
```

Results with

```
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=no
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=enp6s0f0
UUID=0ba5915f-b28f-4720-a501-349fe61503b2
DEVICE=enp6s0f0
ONBOOT=yes
DNS1=127.0.0.1
DNS2=8.8.8.8
DOMAIN=mydomain.net
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_PRIVACY=no
IPADDR=192.168.101.11
PREFIX=24
GATEWAY=192.168.101.254
[root@node1 ~]#
```

**Storage Interface**

The storage interface can be setup during the installation, but I use `nmtui`, initially, and for subsequent installations, I copy the configuration below. Note the use of `PREFIX=30` and `DEFROUTE=no`.

```
[root@node1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-enp1s0f4
```

Results with

```
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=no
IPV4_FAILURE_FATAL=no
IPV6INIT=no
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=enp1s0f4
UUID=9bd69304-4a74-4d75-a1ab-c9fac644b88f
DEVICE=enp1s0f4
ONBOOT=yes
IPADDR=192.168.111.2
PREFIX=30
```

###Name Resolution

If you have a DNS host that resides outside of the cluster, you need to add records for the Storage host and Compute host(s). If not or if you intent is to run the DNS hosts within the cluster, we will need a solution using a combination of `/etc/hosts` and `dnsmasq`. Note that I added our second node in preparation for its build, later.

`root@node1 ~:# vi /etc/hosts`

```
192.168.111.1 nasv.mydomain.net nasv
192.168.101.11 node1.mydomain.net node1
192.168.101.12 node2.mydomain.net node2
192.168.101.21 eng.mydomain.net eng
```

The `dnsmasq` package should already be installed, but it needs to enabled and started.

```
# systemctl enable dnsmasq
# systemctl start dnsmasq
```

During our task above configuring DNS with 127.0.0.1, 8.8.8.8, and 8.8.4.4. on the management interface, `/etc/resolv.conf` should have resulted with:

```
# Generated by NetworkManager
search mydomain.net
nameserver 127.0.0.1
nameserver 8.8.8.8
nameserver 8.8.4.4
```

***
**Warning!**

If name resolution is not correctly working, NFSv4 should not function as desired. For example when testing a NFS export and creating a file, you may observer owner nobody:nobody instead of vdsm:kvm.
***

###Firewall

There continue to be problems with firewalld and oVirt unless manually creating ACLs. oVirt auto-creates ACLs with iptables.

```
# systemctl stop firewalld
# systemctl mask firewalld
```

###Network Manager

The oVirt `hosted-engine --deploy` will error out unless Network Manager has been stopped and disabled.

```
# systemctl stop NetworkManager
# systemctl mask NetworkManager
```

###SELinux

Previously, the oVirt installation and SELinux were problematic. At this time, the prior problems may have been fixed, so this step may be optional. My practice is to set SELinux from enforcing to permissive or disabled, complete initial configuration and installation, clear the audit log, smoke test services to generate log entries, review the audit log, create a security module (if needed) as described [HERE](https://github.com/rharmonson/richtech/wiki/SELinux-&-Building-Security-Modules), then set SELinux to enforcing.

Prior to installation of oVirt, I will set SELinux to permissive.

**Disable SELinux**

```
[root@node1 ~]# sed -i 's/enforcing/permissive/g' /etc/selinux/config /etc/selinux/config && cat /etc/selinux/config

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     permissive - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of permissive.
#     disabled - No SELinux policy is loaded.
SELINUX=permissive
# SELINUXTYPE= can take one of three two values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

The important bit above is `'s/enforcing/permissive/g'`. The string `enforcing` is the string to match and `permissive` is the replacement string. Note a new session or reboot is needed to effect the change or you can execute `setenforce 0` to set SELinux to permissive for the current session.

###36:36
Not strictly a requirement at this stage, however, to test NFS we will need to create user vdsm and group kvm with uid:gid = 36:36.

Execute the following:
```
# groupadd kvm -g 36
# useradd vdsm -u 36 -g kvm
```

##NFS Testing

Prior to installing oVirt, test your storage connectivity. oVirt's website provides a brief and excellent guide found here:

* http://www.ovirt.org/documentation/how-to/troubleshooting/troubleshooting-nfs-storage-issues/

The basic process is to su to user vdsm, mount the NFS export, then create a file to verify access and ownership.

```
[root@node1 ~]# mkdir /tmp/tmpmnt
[root@node1 ~]# su - vdsm -s /bin/bash
Last login: Tue Mar 22 23:36:03 PDT 2016 on pts/2
-bash-4.2$ sudo -n /bin/mount -t nfs -o soft,nosharecache,timeo=600,retrans=6,nfsvers=4 192.168.101.10:/mnt/r10vol/data /tmp/tmpmnt
-bash-4.2$ touch /tmp/tmpmnt/test
-bash-4.2$ ll /tmp/tmpmnt/test
-rw-r--r--. 1 vdsm kvm 0 Mar 22 21:47 /tmp/tmpmnt/test
-bash-4.2$ rm /tmp/tmpmnt/test
-bash-4.2$ exit
[root@node1 ~]# rmdir /tmp/tmpmnt
```

##Compute Host No. 2

At this point you may proceed to building the Storage host or you can repeat the above steps for the second Compute host. Everything will remain the same except that the interface configurations and `/etc/hosts` file will use these values:

* enp6s0f0: 192.168.101.12/24
* enps0f4: 191.168.112.2/30
* nasv: 192.168.112.1/30 <-- `/etc/hosts`

##References

###RHEL 7 General Storage Administration Guide

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Storage_Administration_Guide/Red_Hat_Enterprise_Linux-7-Storage_Administration_Guide-en-US.pdf

###RHEL 7 Networking Guide

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Networking_Guide/Red_Hat_Enterprise_Linux-7-Networking_Guide-en-US.pdf
* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Configure_a_Network_Team_Using-the_Command_Line.html
* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Using_the_NetworkManager_Command_Line_Tool_nmcli.html
* https://docs.fedoraproject.org/en-US//Fedora/23/html/Networking_Guide/sec-Configure_a_Network_Team_Using-the_Command_Line.html
* http://vinzlinux.blogspot.com/2014/12/configuring-network-teaming-using-nmcli.html
* http://linoxide.com/linux-command/interface-nics-bonding-linux/

##Next
Next article in the series is [Virtualization Services with oVirt 3.6 and oVirt Engine Appliance](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Virtualization-Services-with-oVirt-3.6-and-oVirt-Engine-Appliance). 
