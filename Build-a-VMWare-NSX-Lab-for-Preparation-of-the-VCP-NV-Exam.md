# (DRAFT)Build a VMWare NSX Lab for Preparation of the VCP-NV Exam

## Materials List:

1. Workstation or Laptop with
	* i7 or Xeon with Intel VT (or AMD equivalent)
	* 32+ GB RAM
	* 500+ GB SDD
1. VMware Workstation 11 (or 10) installation media
1. VMware ESXi 5.5.0 installation media
1. VMware vCenter 5.5.0 virtual appliance
1. VMware NSX Manager 6.1.2 virtual appliance
1. Windows Server 2008 R2 installation media
1. Windows 7 and/or Linux installation media
1. Vyos Linux Router

## Hardware
I obtained all hardware from Amazon including G750 Asus laptop, Corsair RAM, and Samsung EVO SSD. The laptop is very much overkill, but.. a boy got to have his toys.

## Software

VMware provides evaluations of all of their products. It is advisable to purchase VMware Workstation since you will probably find other uses for it. Their downloads are found here:
```
https://my.vmware.com/group/vmware/downloads

```

Microsoft Server 2008 R2
```
http://www.microsoft.com/en-us/download/details.aspx?id=11093

```

Windows 7 installation media is no longer available from Microsoft's partner, Digital River, bummer. However, you can obtain Windows 7 Enterprise directly from Microsft. In addion, you can try the instructions at the second URL below. Unverified.
```
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-7-enterprise
http://best-windows.vlaurie.com/boot-disks.html#full

```

Alternatively, you could use Server 2012 R2 and Windows 8.1, but in my opinion the Metro interface sucks so use "Classic Shell" to remedy the interface. 
```
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2012-r2
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-8-1-enterprise

```

Regarding Vyos, there is no requirement to use Vyos, specifically, but you do need a router to emulate a physical network. Download the 64 bit ISO from the URL below:
```
http://vyos.net

```

You can use a Linux hosts instead of Windows 7 as virtual machines for testing. My two favourites are CentOS and Mint. I would advise using CentOS minimal installation to conserve resources but the CentOS with a GUI or Mint are better if you have little to no Linux experience.
```
http://www.centos.org/download/
http://www.linuxmint.com/download.php

```

# Installation & Configuration
Due to the number of components, I will not cover in detail the configuration of each one. I will endeavor to provide external references to components I gloss over.

My assumption is your laptop is installed with an operating system and the 500+ GB SSD installed and ready for virtual machines (VMs). I have two disk drives on my laptop, thus the SSD will be dedicated for virtual machine (VM) use. Advise using an external USB hard drive for installation media to conserve space but not a requirement.

## VMware Workstation
Initially, you will need to obtain and install VMware Workstation. After installation, we will need create our virtual-physical network topology. These component will represent physical network layer two and three devices.

###Layer Two; Switch
Using VMware Workstation, we will be creating three networks called management, virtual machine, and transport networks. The two former are self explanatory, however, transport will be used to support the VXLAN protocol.

Our three networks or subnets will be 172.19.201.0/24, 172.19.202.0/24, and 172.19.203.0/24. The networks could be 10.x.x.x or 192.168.x.x and they are contiguous because that is my preference. They only need to be unique and, ideally, reserved for private use.

Create the three networks using the Virtual Network Editor within VMware Workstation. Instructions on its use are found at the URL below. The three networks should be host-only with DHCP disabled--Vyos will be used for DHCP.
```
http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1018697

```

Once completed, we will have the following networks ready for use.
```
vmnet0 = bridged = DHCP = Internet (default)
vmnet2 = host-only = 172.19.201.0/24 = Management
vmnet3 = host-only = 172.19.202.0/24 = Virtual Machine
vmnet4 = host-only = 172.19.203.0/24 = Transport

```

I am assuming your physical network interface is bridged, vmnet0, and using DHCP. 

##Vyos
You can install Vyos using an ISO or OVA appliance. The OVA at `http://vyos.net/wiki/VMWare` gave me problems and, frankly, I don't have the patience to bug fix others VMware appliances. Installing using the 64 bit ISO, version 1.1.3 (current), was painless. Advise using BSD 64 bit, 512 MB RAM, 1 CPU, 2 GB hard disk, 4 network interfaces (vmnet0, vment2, vmnet3, and vmnet4), remove all the crude like floppy, audio, USB, printer, and enter the BIOS/firmware to disable floppy, serial, and parallel ports.

###Layer Three; Vyos Router

![](https://cloud.githubusercontent.com/assets/7966126/6436487/5eb9584c-c065-11e4-874a-5fac9188015a.jpg)
RHarmonson
