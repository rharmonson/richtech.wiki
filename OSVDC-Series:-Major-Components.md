#OSVDC: Major Components
Article 2 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Open-Source-Virtual-Data-Center)

I am intentionally approaching component topics from a high-level. My intent is to communicate terms and concepts sufficient to clearly and concisely to accomplish the goal and objective of this series of articles. If you want to explore the minutia, VMware has excellent technical decomposition documents. For example, https://www.vmware.com/files/pdf/mem_mgmt_perf_vsphere5.pdf. Also, explore OpenStack's documentation found at http://docs.openstack.org/.

##Physical Architecture

A Virtual Data Center smallest building block is a virtualization cluster. A cluster is comprised of one or more shared Storage hosts and two or more Compute hosts, hardware and software based network services, and central management. For production workloads, redundancy of most if not all components may be necessary. For example, redundant storage components implies two more storage hosts, two or more interfaces for each compute host to storage hosts, redundant power supplies, redundant storage controllers, etc. All of which increases the final solution's cost. Typically, how much redundancy is needed will be determined by business requirements. As we move forward, I will "note" opportunities for increasing high-availability through redundancy, but the architecture below is sufficient for a lab or non-production work loads.

![RHarmonson](https://cloud.githubusercontent.com/assets/7966126/13032119/c4034dae-d29b-11e5-8873-14d3384b7141.jpg)

##Storage
There are two primary characteristics of storage in an OSVDC. First, it must meet the input/output operations per seconds (IOPS) of the supported products. For example, high transaction databases or virtual desktops have higher IOPS requirements than a typical web server. Second, it must be accessible by all Compute hosts within a cluster and central management to insure high-availability.

**Requirements**

* Cost
* Open source
* Support iSCSI & NFS
* Automated SMART testing
* Graphic User Interface (GUI)
* Storage monitoring & reporting
* Notification

**Options**

* DRBD
* FreeNAS
* Gluster
* NAS4Free
* OpenFiler
* ZFS on FreeBSD

All options are open source and may be installed on relatively inexpensive hardware found on Amazon or eBay. DRBD and Gluster required additional products for GUI management.

**Selection**

* FreeNAS

I selected FreeNAS, however, for production work loads, Gluster is a serious contender. Gluster is specifically designed to be a distributed storage solution. However, Gluster was not a strong contender using the architecture above with a single Storage host due to its complexity and performance was in question with only one host (untested). Also, the cost of two or three Gluster hosts far exceeded my budget, thus removed from consideration.

The other options all had their weaknesses and strengths. Admittedly, my familiarity with and prior use of FreeNAS for virtualization biased me towards it. I would advise exploring the other options and decide for yourself.

##Compute

A Compute host executions processes for the management or support of virtual machines. Its primary components are processors and memory. Processors need to support a set of instructions specifically designed for virtualization. Intel and AMD processors designed for virtualization have VT-x and RVI, respectively. Also, there must be a sufficient number of CPU cores and memory for the host operating system, management, and hosted virtual machines. Virtual machines access the Compute host's resources through the use of a hypervisor which abstracts physical devices or resources for consumption via native or installed device drivers within the virtual machine.

**Requirements**

* Cost
* Open source
* Central management

**Options**

* CloudStack
* Eucalyptus
* Ganeti
* OpenNebula
* OpenStack
* oVirt (KVM)
* Proxmox
* Xen

All of the above are fine products and met the requirements.

**Selection**

* oVirt

With many months of research, I ended up with OpenStack and oVirt as the final contenders. Most of the above Compute options including OpenStack have multi-tenancy as one of their core design goals. I selected oVirt over OpenStack due to oVirt being significantly less complex. As with my discovery to select a storage platform, all the contenders had weaknesses and strengths. All are worth investigating and deciding for yourself.

***
_Note:_

I am a Red Hat Certified Engineer (RHCE). The selection of oVirt to research as part of this series was because of my awareness of RHEV the paid version of oVirt. It did not, however, influence final decision to use oVirt.
***

##Management
For a single cluster containing two compute hosts, you could make a case that central management is not needed, however, most commercial and open source virtualization solutions require central management for services such as virtual machine templates, high availability, power management, etc. As such, central management is listed as a requirement.

**Requirements**

* Cost
* Open source
* Ease of use

**Options**

* Libvirt
* oVirt Engine

Both options would work, but Libvirt was quckly dismissed do to being rather featureless in comparison to oVirt Engine.

**Selection**

* oVirt Engine

There are many options to managing the KVM hypervisor, but using oVirt Engine is really the most logical choice with oVirt Compute hosts.

##Networking

At the risk of sounding dismissive, networking in a virtual or non-virtual environment fundamentally remains the same unless we are developing overlay and underlay networks for multi-tenancy. The most significant change in networking is *where* network services are provided. We are no longer solely reliant on networking device manufacturers to provide network services. Software is now providing many of the services required for virtualization. Software Defined Networking (SDN) encompasses solutions such as Open vSwitch, Neutron, Linux bonding and bridging, and VMware NSX. We will be using some of the aforementioned services, but multi-tenancy is not included as a requirement.

The theme of this series is "Open Source" but if you have a managed small business switch or router, save the money and use it. This assumes that the device, especially the switch, performance is acceptable for your use case. Also, if you are following this series to build for a SOHO (small office home office), you may utilize your Internet service provider's (ISP) router. Personally, I will not use my ISP's router for they can access and make changes to the device.

###Switch

**Requirements**

* Cost
* Open source
* Ease of use
* Port count

**Options**

* OpenSwitch on ???
* Ubiquiti Networks' EdgeSwtich

**Selection**

* Ubiquiti Networks' EdgeSwtich

There is a growing movement to open switch hardware. However, the hardware appears to be focused on 10 & 40 Gb interfaces. As such the cost is beyond my budget. I did find a 1 Gb model by Pica8, but the cost was still over $4,000. One offering is Ubiquiti Networks' EdgeSwitches which are not open source but based on the once burgeoning community project Vyatta now defunct due to its acquisition by Brocade and subsequent slaughtered.

Ubiquiti Network's switche models have 5, 8, 16, 24, and 48 ports and range in price from $85 to $800. The 24 port lite version which denotes the absence of power of ethernet is under $250 USD. It's a steal!

###Router

**Requirements**

* Cost
* Open source
* Ease of use
* Port count^1

1 added requirement after initial evaluation

**Options**

* DD-WRT on WRT54GL
* ISP's 2Wire
* pfSense on PCEngines APU
* Ubiquiti Networks' EdgeRouter

**Selection**

* Ubiquiti Networks' EdgeRouter

All of the above options would have met the technical requirements for the cluster. My own requirements of cost, open source, and ease of use where met by DD-WRT and pfSense but I was dissatisfied with the number of ports and added, later, as a requirement. The most compelling reasons for selecting the Ubiquiti Networks' EdgeRouter was cost and its use the same Network OS as the selected switch. With routers with 3, 4, 5, and 8 ports, ranging from $95 to $325 USD, and network OS based on Vyatta what is not to like?

##Next
Next article in the series is [OSVDC Series: Hardware](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-Hardware). 
