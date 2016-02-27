#[DRAFT]OSVDC: Hardware Requirements
Article 3 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
February 17, 2016

**Series authoring in-progess**

Return for updates!

***

FreeNAS 9.3, oVirt 3.6, and Ubiquiti Networks platforms have their own technical requirements that influence the final solution design for the OSVDC cluster. The purpose of this article is to provide the audience technical references and major considerations for selecting hardware for each platform.

***

Note to author (me):

Need to add more references!
***

![Cluster with Platforms](https://cloud.githubusercontent.com/assets/7966126/13108562/baee6534-d528-11e5-87e9-13a655d06924.jpg)

## Storage: FreeNAS 9.3

FreeNAS hardware requirements can be found at http://www.freenas.org/hardware-requirements/.

As a point of comparison, FreeNAS' recommended requirements are:

* Multicore 64 bit processor
* 16 GB ECC RAM (minimum 8 GB)
* 16 GB USB flash boot drive
* Direct attached disks (storage)
* 1 NIC


###Storage Hardware Considerations

**Processor**

The requirement "Multicore 64 bit processor" doesn't really give you much to select a processor. However, consider the following. I have no intention of installing FreeNAS plugins or using deduplication. These two items are examples of processes that could tax a processor. My previous experience using a dual core Pentium processor did not result in 100% CPU utilization. An i3 dual core with hyper-threading is an improvement over the Pentium.

**RAM**

The rule of thumb for RAM on a FreeNAS host is a minimum 8 GB with 1 GB for every 1 TB of storage. See jgreco's [POST](https://forums.freenas.org/index.php?threads/ram-requirement-still-1gb-per-1tb-even-if-mirroring.22530/#post-134551) for details. With eight drives with 2 TB capacity, the result is approximately 16 TB disk or 8 TB usable storage. The actually disk and usable storage is less than the aforementioned but better to error on the side of caution.

Calculating RAM requirements using minimum 8 GB + 1 GB x (TB storage) results with either

* Disk Storage: 8 + 1(16) = 32

* Usable Storage: 8 + 1(8) = 16

I opted 32 GB of RAM for the cost of 16 GB of ECC RAM was less than one disk. Also, ZFS benefits from more RAM and building with 32 GB RAM gives me the headroom to add additional or upgrade to larger disks.

Use of non-ECC versus ECC RAM will, eventually, result in data corruption in memory then written to disk. The low cost of ECC DDR3 RAM does not justify the risk.

**Disk Drives**

At the time of purchase Western Digital (WD) Red drive price break was at 3 TB with WD Red Pro drive at 2 TB. The 2 TB Red Pro drives costs was $25 or less over the 3 TB Red drives. The Red Pro has significantly reduced latency or response time over the Red, but otherwise the improved throughput or IOPS are negligible. 

**ZFS Pool Configuration**

FreeNAS ZFS pool recommended configuration for virtual machines is an array of mirrors. Essentially, the result is like a RAID 10. The minimum drive count is four with each additional mirror pair furthering performance by striping read and writes across more mirrors. The use of striping across mirrors will provide a good balance with the performance of write and read operations at the expense of usable storage.

**SLOG**

A SLOG is not a requirement. In fact, I have built several FreeNAS appliances in the past without a SLOG device. However, using the Intel DC S3700 SSD per the FreeNAS forums will provide the benefit of the use of a supercapacitor SSD and increase performance with synchronous writes.

**Storage Controller**

The LSI 2308 storage controller has one important feature. You can install firmware that changes it from IR mode (RAID) controller to a IT mode (JBOD). For FreeNAS' ZFS pools, IT mode provides better performance than IR mode.

**Network**

The FreeNAS node needs interfaces participating in a management network and storage network. The selected system board has two 1 Gb interfaces which will be link aggregated for fail-over. The storage network will be direct attached due to the cost of 10 Gb network switches. There will be no redundancy for each node to the storage network, but there will be two nodes that fail-over virtual machines should one be disconnected from storage.

***
Note:

For production work loads, you will want Storage network redundancy. Install either a four port 10 Gb NIC or two dual port 10 Gb NICs for a two Compute host cluster. There is a point where further 10 Gb NICs or HBAs cannot be installed on a Storage node. A 10 Gb switch will be needed. Also, I am using the Chelsio T520-SO-CR which supports TCP Offload Engine (TOE) to reduce CPU overhead. For iSCSI, FCoE, or iWarp offload, consider purchasing the more expensive Chelsio model T520-CR.

***

###Proposed Storage node hardware

* LSI 2308 storage controller; LSI is now Avago
* Intel Core i3 Processor (Haswell) 3.8 GHz with 2 cores, 4 threads, ECC memory support
* 16 GB USB flash boot drive
* 32 GB ECC RAM
* 2 x 1 Gb NIC for management network
* 2 x 10 Gb NIC for storage network
* 8 Western Digital Red Pro 2 TB
* 1 Intel DC S3700 SSD

FreeNAS is based on FreeBSD. Check its list of supported hardware found at https://www.freebsd.org/relnotes/9-STABLE/hardware/.

##Compute: oVirt

oVirt Node requirements are:

* Dual core processor
* CPU support for Intel VT or AMD-V
* 16 GB RAM
* 50 GB Storage
* 2 x 1 Gb NIC

###Compute Hardware Considerations

Unlike the Storage node, the Compute node and oVirt on CentOS requirements are very rudimentary. Most important considerations are virtualization support, CPU core count and sufficient RAM for virtual machine work loads.

**Processor**

A number of differing factor influenced my selection of the processor.

* Intel continues to have better efficiency with less heat than AMD
* Intel VT-x
* Quad Core
* Single socket per Compute nodes meets my work load requirments
* ECC RAM support

***
Note:

Your work loads may require more processor cores and/or RAM. If so, you will need to scale-out by increasing the number of Compute nodes or scale-up by purchase hardware that permits dual processor sockets and more RAM per Compute node.
***

**Networking**

In addition to management and storage networks, one or more virtual machine networks is needed. I have chosen to separate the traffic from other networks by using additional 1 Gb network interfaces.

###Proposed Compute node hardware

* Intel Xeon E3-1230V3 Processor 4 cores, 8 threads, ECC memory support
* 32 GB USB flash boot drive
* 32 GB ECC RAM
* 2 x 1 Gb NIC for management network
* 2 x 1 Gb NIC for virtual machine network
* 1 x 10 Gb NIC for storage network

##Network

**Switch**

Do a port count and make sure to have sufficient ports for growth.

For example, assuming redundant 1 Gb links for management, you will need nothing less than six ports for two Compute nodes and one Storage node. Using redundant 1 Gb links for the virtual machine network results with four ports for the two Compute nodes. If using Intelligent Platform Management Interface (IPMI), think iLo or DRAC, an additional three 1 Gb interfaces. If you are not using direct attached storage, make sure to add those as well. Add one port to the router and another port for connecting your laptop or management workstation.

* port count = 6 (mgmt) + 4 (vm) + 1 (mgmt: laptop) + 3 (ipmi) + 1 (router) = 15

* or 15 (above) + 6 (storage) = 21

A twenty-four port switch meets requirements and provides additional capacity for *some* expansion.

**Router**

For my environment, I can justify five router interfaces, so I opted to purchase an eight port router for future expansion. Three or five interfaces, generally, is sufficient for a sandbox or small business.

##Next
Next article in the series is [Hardware Selection](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Hardware-Selection).