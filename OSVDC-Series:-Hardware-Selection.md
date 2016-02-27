#[DRAFT]OSVDC: Hardware Selection
Article 4 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
February 17, 2016

**Series authoring in-progess**

Return for updates!

***

Primary considerations in selecting hardware is **cost** and technical requirements. I initial budgeted $4,500 but with the addition of 10 Gb storage network and the Ubiquiti Networks router/firewall, I spent just over $5,500 USD.

**Grand Total: $5245 USD + tax or approximately $5,650 with tax**

Pricing last updated February 2016

##Storage Host

**Total: $2,489 USD + tax**

For the Storage and Compute nodes, I used standard form factors that can be acquired from Amazon or eBay. If you deviate, it is advisable to research the hardware compatibility list for the hardware or operating system. I verified supportability with the devices given below. Lastly, if you have access to enterprise servers like HP or Dell that meet the prerequisites, then by all means use them.

###Case

Primary concerns for the computer case is the number of drive bays, case volume, and air flow.

The power supply is important so pick wisely. Look for longevity, warranty, and consider bumping up to Gold or Platinum versus Bronze if the cluster will be utilized twenty-four hours a day. Bronze, silver, gold, and platinum are progressively more efficient resulting in a lower utility bill.

* 1 unit, $110.00 USD depending on model, Fractal Design Define R4 or R5 Gaming Case Cases, e.g. FDCADEFR5TI or FDCADEFR5BKW.
* 1 unit, $12.00 USD, Fractal Design Case Fan Cooling FD-FAN-DYN-GP14-WT; note: must be used for R5 Front drive fan, however, unnecessary if using R4 case.
* 2 or 3 units, $12.00 USD, Fractal Design Case Fan Cooling FD-FAN-SSR3-140-WT; note: cannot be used for R5 front disk drive cooling fans. Install in top positions.
* 1 unit, $87.00 USD, Seasonic SSR-450RM ATX 12V/EPS 12V 450-Watt 80 Plus Gold certified PFC Power Supply

**subtotal: $245 + tax**

###System

I would advise using Supermicro system boards for they are designed for the intended purpose. A server! Specific requirements are a FreeNAS supported storage controller and sufficient SAS/SATA ports. In addition, select at least a dual core processor that supports ECC RAM. ECC RAM is highly advised for non-ECC RAM can silently corrupt data in RAM before writing to disk. How important is your data and time?

* 1 unit, $246.50 USD, Supermicro X10SL7-F uATX DDR3 1600 LGA 1150 Motherboard
* 1 unit, $147.00 USD, Intel Core i3 Processor 3.8 2 NA BX80646I34370
* 2 units, $116.50 USD, Crucial 16GB Kit (8GBx2) DDR3/DDR3L-1600MT/s (PC3-12800) DR x8 ECC UDIMM Server Memory CT2KIT102472BD160B/CT2CP102472BD160B

**subtotal: $626 + tax**

###OS Storage

Use a flash drive. It is cheap and the Supermicro system board has an on-board USB port for the purpose of installing an operating system.

* 1 unit, $10.00 USD, SanDisk Ultra Fit™ CZ43 16GB USB 3.0 Low-Profile Flash Drive Up To 130MB/s Read- SDCZ43-016G-G46

**subtotal: $10.00 + tax**

###Storage

Find a balance between cost and performance but I advise using "NAS" disks versus green or energy saving models. Sadly, NAS disks are essentially what we purchased prior to *green* drives but now we pay a premium for the privilege. My preference is WD Red to WD Red Pro drives. As such, I dropped disk capacity and bought the WD Red Pro drives for a bump in performance.

To SLOG or not to SLOG? Hit FreeNAS's forums and do a bit of research but I found this [forum post](https://forums.freenas.org/index.php?threads/some-insights-into-slog-zil-with-zfs-on-freenas.13633) by jgreco to be the most useful. I will be using NFS which uses synchronous writes, thus benefits from a good SLOG device.

* 4 or 8 units for RAID10, $135.00 USD, WD Red Pro 2TB NAS Hard Drive: 1 to 16-Bay Enterprise RAID: 3.5-inch, SATA 6 Gb/s, IntelliPower, 64MB Cache, WD2001FFSX
* 1 unit (optional) for FreeNAS SLOG, $175 USD (used), Intel DC S3700 400 GB SSD, SSDSC2BA400G301

**subtotal: $1,255 + tax**

###Network Interface Card

For management and virtual machines interfaces, 1 Gb interfaces will be used. I advise considering 10 Gb interfaces for the storage network, but if the cost is a concerned using one or two 1 Gb interfaces will work and you can upgrade later.

* 1 unit, $209 USD, Chelsio T4/T5 10 Gb models; selected T520-SO-CR (ebay)
* 2 units, $30 USD, Chelsio SM10GSR 10 Gb Transceivers (ebay)
* 2 units, $42 USD, Chelsio SRCable3M (ebay)

**subtotal: $353.00**

Alternatively, you could use 1 Gb dual port NIC and bond the interfaces

* 1 unit, $42 USD, Intel PRO/1000 Pt Dual Port Server Adapter

##Compute Host

**Total: $2196 USD + tax**

**Cost per host: $1098 USD + tax**

###Case

* 1 unit, $60.00 USD, Antec 300 Case
* 2 units, $10.00 USD, Antec TrueQuiet 120 120mm Case Cooling Fan
* 1 unit, $87.00 USD, Seasonic SSR-450RM ATX 12V/EPS 12V 450-Watt 80 Plus Gold certified PFC Power Supply

**subtotal: $157.00 + tax**

###System

* 1 unit, $160.00 USD, Supermicro Motherboard Micro ATX DDR3 1600 LGA 1150 Motherboards X10SLL+-F-O
* 1 unit, $257.00 USD, Intel Xeon E3-1230V3 Haswell, 3.3GHz, 8MB L3 Cache LGA 1150, 80W Quad-Core Server Processor BX80646E31230V3
* 2 units, $116.50 USD, Crucial 16GB Kit (8GBx2) DDR3/DDR3L-1600MT/s (PC3-12800) DR x8 ECC UDIMM Server Memory CT2KIT102472BD160B/CT2CP102472BD160B

**subtotal: $650 + tax**

###OS Storage

Again, use a flash drive. Make sure to use at least 32 GB for you should have approximately 16 GB for swap with 16 GB of RAM for CentOS or Fedora. That leaves 16 GB for OS.

* 1 unit, $10.00 USD, SanDisk Ultra Fit™ CZ43 32GB USB 3.0 Low-Profile Flash Drive Up To 130MB/s Read- SDCZ43-032G-G46

**subtotal: $10.00 + tax**

###Network Interface Card

* 1 unit, $209 USD, Chelsio T4/T5 10 Gb models; selected T520-SO-CR (ebay)
* 1 units, $30 USD, Chelsio SM10GSR 10 Gb Transceiver (ebay)
* 1 unit, $42 USD, Intel PRO/1000 Pt Dual Port Server Adapter

**subtotal: $281.00**

##Network

**Total: $560 USD + tax**

###Switching

Any of Ubiquiti Networks' EdgeSwitch products or a small business alternative.

* 1 unit, $235.00 USD, Ubiquiti Networks EdgeSwitch Lite, model ES-24-LITE

###Routing

Any of Ubiquiti Networks' EdgeRouter products, a small business alternative, or the router provided by your ISP.

* 1 unit, $325.00 USD, Ubiquiti Networks EdgeRouter Pro, model ERPro-8

***
*Note:*

The selected EdgeRouter rocks but it does have two 20 mm fans. The entire setup including the Storage node are by design very quiet. The ERPro-8 is damn noisy. If noise is an issue, I would advise the EdgeRouter Lite, model ERLite-3, which is approximately $90 USD on Amazon with a five star rating, three 1 Gb interfaces, and Enterprise class features.
***

##Optional Accessories
The following items are optional and are not included in cost calculations.

To install operating systems and upgrade firmware, consider purchasing an external USB CDROM drive and/or a couple inexpensive USB flash drives.

* 1 unit, $15.00 USD, Esky External USB Slim CDROM / CD-RW Optical Drive, operating system installation
* 2 to 3 units, $4.17 USD, SanDisk Cruzer Blade CZ50 8GB USB 2.0 Flash Drive, SDCZ50-008G-AFFP

A UPS is not really optional for a Storage node, but..

* 1 unit, $100 to $400 USD, UPS for the Storage node, advise looking at the APC or CyberPower brand; research carefully for your location and PSU compatibility

##Next
Next article in the series is X. 