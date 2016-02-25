#[DRAFT]OSVDC Series: Storage Node Build with FreeNAS 9.3
Article x of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Prerequisites
An internet connection and connectivity from a desktop or laptop to the Storage node is necessary to complete the steps in this article. You do not need to have your *finished* network solution in place. We will integrate all the pieces prior to the installation of oVirt.

##Assemble Hardware

If you have no or little experience in assembling computer components, please review the following for help. Youtube is an excellent resource, too. Prevention of ESD is *very* important!

* [ElectroStatic Discharge](http://www.computerhope.com/esd.htm)
* [Lifehacker's How to Build a Computer](http://lifehacker.com/5827491/how-to-build-a-computer-from-scratch-lesson-3-building-the-computer)

##Update System Board BIOS (firmware)

Per Supermicro's website, flashing or upgrading the system board void the warranty. Sounds like bull**** to me but consider yourself warned. If you do not have the most current BIOS, download the BIOS update here:

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SL7-F.cfm

* Select "Update Your BIOS"

After download, open the archive and read and follow the instructions carefully.

##Update "BMC/IPMI Firmware"

Update the BMC/IPMI firmware is you do not have the current by downloading the archive from here:

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SL7-F.cfm

* Select BMC/IPMI Firmware

After download, open the archive and read and follow the instructions carefully.

While you are waiting for the firmware to be updated, consider reading [Best Practices BMC Security](http://www.supermicro.com/products/nfo/files/IPMI/Best_Practices_BMC_Security.pdf).

##Update LSI (Avago) 2308 Storage Controller Firmware

With FreeNAS 9.3, you will want to flash the firmware from IR mode (RAID) to IT mode (JBOD) and it will complain if it is not version 20 as of February 2016. Download the firmware and read the instructions within the archive found here:

ftp://ftp.supermicro.com/driver/SAS/LSI/2308/Firmware/IT

Before proceeding, review Supermicro's FAQ "How do I upgrade firmware for onboard LSI 2308 in X10SL7-F?" found here:

http://www.supermicro.com/support/faqs/faq.cfm?faq=19429

##Burn-in

It is never a bad idea to leave the assembled system running for a day or two to burn-in. You can, also, use software to stress test the system but I have not found a good one that does not require installing an operating system first. At a later date I may explore [Phoronix Test Suite](http://www.phoronix-test-suite.com/). It looks to have real potential.

##Obtain FreeNAS

I am using the FreeNAS 9.3 Stable release dated 201602031011. The most recent installation packages and SHA256 checksums are found here:

http://download.freenas.org/latest/x64/

FreeNAS has some of the better documentation for an Open Source project. The FreeNAS 9.3 User Guide is found here:

http://doc.freenas.org/9.3/freenas.html#

##Install FreeNAS
Installation (and upgrade) instructions and details can be found here:

http://doc.freenas.org/9.3/freenas_install.html

You can install FreeNAS using a CD, USB flash drive, or Supermicro's [BMC/IPMI](ftp://ftp.supermicro.com/CDR-0010_2.10_IPMI_Server_Managment/Manuals/Installation_20.pdf).

###BMC/IPMI

To install using the management interface (BMC/IPMI), I would advise installing Supermicro's IPMI utilities before proceeding. Supermicro requires the use of a non-public email domain but immediately permits access using any acceptable email address. The specific utility of interest is IPMIView. With three nodes using IPMI, this will simply future management of the hosts.

http://www.supermicro.com/solutions/SMS_IPMI.cfm

IMPI User Manual

ftp://ftp.supermicro.com/utility/IPMIView/IPMIView20.pdf

You will need to connect the IPMI interface to the switch, then launch the IPMIView applicaiton or, alternatively, connect 

http://serverfault.com/questions/237854/how-to-install-os-remotly-using-supermicro-ipmi

***need to verify order and selections below***

1. Login to IPMI; https://IP/page/login.html
1. Mount installation image; select "Remote Control" then "Virtual Media"
1. Open remote control; select "Remote Control" then "Launch Console"
1. Restart server; select Remote Control" then "Power Control"
1. Change BIOS boot priority order if necessary
1. Install operating system
1. Umount installation Image
1. Complete!

***
*Security Consideration*

Access to BMC/IPMI like all privileged services should be carefully restricted. Firewall dependencies and best practices per Supermicro for BMC/IPMI are found here:

http://www.supermicro.com/products/nfo/files/IPMI/Best_Practices_BMC_Security.pdf
***

##Connectivity
If you are using DHCP on your LAN, you should be connected and ready. The IP address the web service is utilizing will be shown on the console after installation. If not, compete the following tasks at FreeNAS' console:

1. Select option 1, set the appropriate IP address and subnet mask
1. Select option 4, set the default route
1. select option 6, set a DNS host, e.g. 8.8.8.8 (Google)

##Upgrade FreeNAS

Using a desktop and a browser

1. Enter the IP address of the Storage node as shown on the console, e.g. http://192.168.1.34
1. Enter root and the password you set during installation
1. Close the configuration wizard if it appears
1. Select System
1. Select Update
1. Complete updates and reboot

##FreeNAS Configuration


###SLOG Device Preparation


###ZFS Pool


###Datasets


###NFS Shares


##Next
Next article in the series is [x](x). 