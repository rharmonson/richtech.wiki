#[DRAFT]OSVDC Series: Storage Node Build with FreeNAS 9.3
Article x of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Assemble Hardware

If you have no or little experience in assembling computer components, please review the following for help. Youtube is an excellent resource, too. Prevention of ESD is *very* important!

* [ElectroStatic Discharge](http://www.computerhope.com/esd.htm)
* [Lifehacker's How to Build a Computer](http://lifehacker.com/5827491/how-to-build-a-computer-from-scratch-lesson-3-building-the-computer)

##Update System Board BIOS (firmware)

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SL7-F.cfm

Select "Update Your BIOS"

##Update IPMI Firmware

http://www.supermicro.com/products/motherboard/Xeon/C220/X10SL7-F.cfm

Select BMC/IPMI Firmware

##Update LSI (Avago) 2308 Storage Controller Firmware

ftp://ftp.supermicro.com/driver/SAS/LSI/2308/Firmware/IT

##Burn-in

???

##Obtain FreeNAS

I am using the FreeNAS 9.3 Stable release dated 201602031011. The most recent installation packages and SHA256 checksums are found here:

http://download.freenas.org/latest/x64/

FreeNAS has some of the better documentation for an Open Source project. The FreeNAS 9.3 User Guide is found here:

http://doc.freenas.org/9.3/freenas.html#

##Install FreeNAS
Installation (and upgrade) instructions and details can be found here:

http://doc.freenas.org/9.3/freenas_install.html

##Upgrade FreeNAS


##FreeNAS Configuration


###Management Interfaces


###SLOG Device Preparation


###ZFS Pool


###Datasets


###NFS Shares

