# (DRAFT)VMWare NSX Lab for the VCP NV Exam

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

###VMware
VMware provides evaluations of all of their products. It is advisable to purchase VMware Workstation since you will probably find other uses for it. Their downloads are found here:
```
https://my.vmware.com/group/vmware/downloads

```

###Microsoft Server 2008 R2
```
http://www.microsoft.com/en-us/download/details.aspx?id=11093

```

###Windows 7
Windows 7 installation media is no longer available from Microsoft's partner, Digital River, bummer. However, you can obtain Windows 7 Enterprise directly from Microsft. In addion, you can try the instructions at the second URL below. Unverified.
```
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-7-enterprise
http://best-windows.vlaurie.com/boot-disks.html#full

```

###Server 2012 R2 & Windows 8.1
Alternatively, you could use Server 2012 R2 and Windows 8.1, but in my opinion the Metro interface sucks so use "Classic Shell" to remedy the interface. 
```
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2012-r2
http://www.microsoft.com/en-us/evalcenter/evaluate-windows-8-1-enterprise

```

###Vyos
Regarding Vyos, there is no requirement to use Vyos, specifically, but you do need a router to emulate a physical network. Download the 64 bit ISO from the URL below:
```
http://vyos.net

```

###Linux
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

NOTE: Host-only virtual network by default use x.x.x.1 IP address to permit routing between the workstation and the host-only virtual network. Thus, you cannot use x.x.x.1 as the interface for your layer three device or router.

Once completed, we will have the following networks ready for use.
```
vmnet0 = bridged = DHCP = Internet (default)
vmnet2 = host-only = 172.19.201.0/24 = Management
vmnet3 = host-only = 172.19.202.0/24 = Virtual Machine
vmnet4 = host-only = 172.19.203.0/24 = Transport

```

I am assuming your physical network interface is bridged, vmnet0, and using DHCP. 

##Vyos

Vyos is a open source router, firewall, and VPN operating system based on Debian. You can find additional information and downloads at `vyos.net`.

You can install Vyos using an ISO or OVA appliance. The OVA at `http://vyos.net/wiki/VMWare` gave me problems and, frankly, I don't have the patience to bug fix others VMware appliances. Installing using the 64 bit ISO, version 1.1.3 (current), was painless. Advise using BSD 64 bit, 512 MB RAM, 1 CPU, 2 GB hard disk, 4 network interfaces (vmnet0, vment1, vmnet2, and vmnet3), remove all the crude like floppy, audio, USB, printer, and enter the BIOS/firmware to disable floppy, serial, and parallel ports.

## Virtual Machine Creation
After download of the installation ISO, create a new virtual machine specifying the following:
* Linux BSD 6 64 bit
* 1 CPU
* 512 MB RAM
* NAT or Bridge NIC
* 2 GB, LSI Logic, SCSI Disk

Note: Creating a 'New Virtual Machine' in VMware Workstation 11 using 'Typical' will use the specifications above with the exception you will need to specify 2 GB versus 20 GB disk size. Also, when using VMware Workstation and selecting an initial network interface card, I would advise either select NAT or Bridged. I prefer Bridged if I expect to be connecting outside of the lab. If using a hypervisor, eg. ESXi, the decision is unnecessary.

Due to the very small disk size, I preallocate, but it is not required. In addition, customize hardware and remove the following:
* USB Controller
* Sound Card
* Printer

If you did not mount the Vyos installation media during the creation of the virtual machine, do so before moving to the next step.

Next, power-on to firmware or BIOS and disable all unneeded devices. With VMware Workstation I disable Legacy Floppy A, then under 'Advanced' and 'I/O Device Configuration' disable all items:
* Serial ports
* Parallel port
* Floppy controller

Exit saving changes. After the power cycle, Vyos should load and execute from the ISO to complete with a login prompt "Welcome to Vyos - vyos tty1, vyos login:."

Note you may see an error being generated to the console "INIT: Id "TO" respawning too fast: disabled for 5 minutes." This can be safely ignored and we will correct below. Hit [enter] if the message is displayed to login using user name `vyos` and password `vyos`.

## Vyos Install
After login using user `vyos` and password `vyos` we need to install Vyos to our virtual machine's disk.
```
$ install image
```

Accept the defaults until prompted with `This will destroy all data on /dev/sda. Continue? (Yes/No) [No]:` and respond with `y`

Continue the installation accepting the defaults and provide a new password for user 'vyos.'

Installation completes with `Done!` then execute `reboot` and respond with `y` to reboot.

At this point, you may unmount the installation media.

## Vyos Configuration

Login as Vyos and enter configuration mode
```
$ configure
[Edit]
#
```

You will see two indicators that you are in configuration mode. The most obvious is `[Edit]` and the second is the prompt has changed from `$` to `#`. Like previous network operating systems, command syntax is contextual and does not require typing the complete command for generally the first three character will suffice. In addition, hit [tab] for auto-completion or a display of available commands fitting your current context and typed text. Lastly, to exit configure mode use the `exit` command.

### Disable TTyS0 (serial) Console

Before moving forward, let's get rid of the annoying "INIT: Id "TO" respawning too fast: disabled for 5 minutes." message on the console by disable TTyS0 then rebooting. Why would you want TTyS0? If you were installing Vyos on hardware without a VGA display, a serial communication port would be required to install and configure prior to having access via SSH.

```
[Edit]
# delete system console device ttyS0
# commit
# save
# exit
$ reboot

```

### Set Host Name
Configure firewall host name.
```
[Edit]
# set system host-name myfw.mydomain.net
# show system host-name
>host-name myfw.mydomain.net
# commit
# save
```
### Set Name Server
Configure DNS for the firewall. Execute the command for each DNS host. This command is additive.
```
[Edit]
# set system name-server 8.8.8.8
# show system name-server
+name-server 8.8.8.8
# commit
# save
```

### Set Interface to DHCP
```
[Edit]
# set interfaces ethernet eth0 address dhcp
# set interfaces ethernet eth0 description 'OUTSIDE'
# show interfaces ethernet eth0
+address dhcp
+description OUTSIDE
 duplex auto
 hw-id ##:##:##:##:##:##
 smp_affinity auto
 speed auto
# commit
[ interfaces ethernet eth0 address dhcp ]
Starting DHCP client on eth0 ...
# save
# ip addr
```

The last command `ip addr` should result with eth0 having an inet address provided by DHCP. If not, backup and review the instructions or verify the virtual machine network interface settings.

### Set Service SSH
To effectively manage the firewall, it is time to enable SSH. Besides, you may not have had copy and past functionality up to this point. SSH will simplify moving forward with this tutorial.
```
[Edit]
# set service ssh
# show service
+ssh {
+}
# commit
[ service ssh ]
Restarting OpenBSD Secure Shell server: ssh.
# save
```

If you didn't note eth0's IP address, execute `ip addr` and jot down its inet (IP) address. Open you favorite SSH client, specify the IP address, and provide the credentials to login. When done, `exit` to close the SSH session.

If you are new to SSH, I would advise using the venerable PuTTY for Windows. In Linux, just use the built-in client. PuTTY and its checksums can be found at the authors website given below. I would not advise downloading from other sources.
```
http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
```

###Create Interfaces

Our network topology will consist of four networks.

| Description | IP Address | Interface | vmnet |
| --------- | ------------------------ | --------- | --------- |
| OUTSIDE | DHCP | eth0 | vmnet0 |
| MANAGEMENT| 172.19.201.0/24 | eth1 | vmnet1 |
| VIRTUALMACHINE | 172.19.202.0/24 | eth2 | vmnet2 |
| TRANSPORT | 172.19.203.0/24 | eth3 | vmnet3 |

By default, your vyos virtual machine has one interface. We will be adding three additional interfaces for Management, Virtual Machines, and Transport virtual network subnets. The interfaces will be host-only with DHCP disabled. Below is a video tutorial and instructions by VMware on how to use the Virtual Network Editor.
```
http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1018697
```

Once you have completed, `poweroff` the vyos virtual machine and edit the virtual machine settings. Add three new network adapters, one for each host-only networks by specifying "Custom: Specific virtual network." Power on the machine, login, and execute `ip addr` which will result with:
```
vyos@myfw:~$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:c4:fb:99 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.223/24 brd 192.168.1.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fec4:fb99/64 scope link
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:c4:fb:a3 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::20c:29ff:fec4:fba3/64 scope link
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:c4:fb:ad brd ff:ff:ff:ff:ff:ff
    inet6 fe80::20c:29ff:fec4:fbad/64 scope link
       valid_lft forever preferred_lft forever
5: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:c4:fb:b7 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::20c:29ff:fec4:fbb7/64 scope link
       valid_lft forever preferred_lft forever
vyos@myfw:~$
```

### Set Interfaces
1. To set an address for an interface, the syntax is `set interfaces ethernet eth# address ###.###.###.###/##`
1. To set a description for an interface, the syntax is `set interfaces ethernet eth# description 'STRING'`
1. To set duplex for an interface, the syntax is `set interfaces ethernet eth1 duplex auto`
1. To set the speed for an interface, the syntax is `set interfaces ethernet eth1 speed auto`
1. To set the smp affinity for an interface, the syntax is `set interfaces ethernet eth1 smp_affinity auto`

For duplex, speed, and smp affinity the default value is "auto." For the purpose of demonstrating the syntax and resulting configuration, I will set them.

*****
***DANGER***
*****
You cannot configure the router interfaces using the virtual subnet IP address of x.x.x.1 for that IP address is reserved for use by VMware Workstation to route traffic between the host/workstation to the virtual subnet. If you do, the symptom is intermittent connectivity due to missing information in the router's ARP table.
***

```

[edit]
vyos@myfw# set interfaces ethernet eth1 description 'MANAGEMENT'
[edit]
vyos@myfw# set interfaces ethernet eth1 address 172.19.201.254/24
[edit]
vyos@myfw# set interfaces ethernet eth1 duplex auto
[edit]
vyos@myfw# set interfaces ethernet eth1 speed auto
[edit]
vyos@myfw# set interfaces ethernet eth1 smp_affinity auto
[edit]
vyos@myfw# set interfaces ethernet eth2 description 'VIRTUALMACHINE'
[edit]
vyos@myfw# set interfaces ethernet eth2 address 172.19.202.254/24
[edit]
vyos@myfw# set interfaces ethernet eth2 duplex auto
[edit]
vyos@myfw# set interfaces ethernet eth2 speed auto
[edit]
vyos@myfw# set interfaces ethernet eth2 smp_affinity auto
[edit]
vyos@myfw# set interfaces ethernet eth3 description 'TRANSPORT'
[edit]
vyos@myfw# set interfaces ethernet eth3 address 172.19.203.254/24
[edit]
vyos@myfw# set interfaces ethernet eth3 duplex auto
[edit]
vyos@myfw# set interfaces ethernet eth3 speed auto
[edit]
vyos@myfw# set interfaces ethernet eth3 smp_affinity auto
[edit]
vyos@myfw# show interfaces ethernet
 ethernet eth0 {
     address dhcp
     description OUTSIDE
     duplex auto
     hw-id 00:0c:29:c4:fb:99
     smp_affinity auto
     speed auto
 }
 ethernet eth1 {
     address 172.19.201.254/24
     description MANAGEMENT
     duplex auto
     hw-id 00:0c:29:c4:fb:a3
     smp_affinity auto
     speed auto
 }
 ethernet eth2 {
     address 172.19.202.254/24
     description VIRTUALMACHINE
     duplex auto
     hw-id 00:0c:29:c4:fb:ad
     smp_affinity auto
     speed auto
 }
 ethernet eth3 {
     address 172.19.203.254/24
     description TRANSPORT
     duplex auto
     hw-id 00:0c:29:c4:fb:b7
     smp_affinity auto
     speed auto
 }
[edit]
vyos@myfw# commit
[edit]
vyos@myfw# save
Saving configuration to '/config/config.boot'...
Done
[edit]
```

### Set Service DHCP Server
To configure DHCP services for MANAGEMENT, VIRTUALMACHINE, and TRANSPORT virtual networks, use the following:
```
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH1_POOL subnet 172.19.201.0/24 start 172.19.201.192 stop 172.19.201.224
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH1_POOL subnet 172.19.201.0/24 default-router 172.19.201.254
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH1_POOL subnet 172.19.201.0/24 dns-server 8.8.8.8
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH1_POOL subnet 172.19.201.0/24 dns-server 8.8.4.4
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH2_POOL subnet 172.19.202.0/24 start 172.19.202.192 stop 172.19.202.224
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH2_POOL subnet 172.19.202.0/24 default-router 172.19.202.254
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH2_POOL subnet 172.19.202.0/24 dns-server 8.8.8.8
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH2_POOL subnet 172.19.202.0/24 dns-server 8.8.4.4
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH3_POOL subnet 172.19.203.0/24 start 172.19.203.192 stop 172.19.203.224
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH3_POOL subnet 172.19.203.0/24 default-router 172.19.203.254
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH3_POOL subnet 172.19.203.0/24 dns-server 8.8.8.8
[edit]
vyos@myfw# set service dhcp-server shared-network-name ETH3_POOL subnet 172.19.203.0/24 dns-server 8.8.4.4
[edit]
vyos@myfw# show service dhcp-server
+shared-network-name ETH1_POOL {
+    subnet 172.19.201.0/24 {
+        default-router 172.19.201.254
+        dns-server 8.8.8.8
+        dns-server 8.8.4.4
+        start 172.19.201.192 {
+            stop 172.19.201.224
+        }
+    }
+}
+shared-network-name ETH2_POOL {
+    subnet 172.19.202.0/24 {
+        default-router 172.19.202.254
+        dns-server 8.8.8.8
+        dns-server 8.8.4.4
+        start 172.19.202.192 {
+            stop 172.19.202.224
+        }
+    }
+}
+shared-network-name ETH3_POOL {
+    subnet 172.19.203.0/24 {
+        default-router 172.19.203.254
+        dns-server 8.8.8.8
+        dns-server 8.8.4.4
+        start 172.19.203.192 {
+            stop 172.19.203.224
+        }
+    }
+}
[edit]
vyos@myfw# commit
[edit]
vyos@myfw# save
Saving configuration to '/config/config.boot'...
Done
[edit]
```


### Set Source NAT <--NEED TO TEST
To permit MANAGEMENT, VIRTUALMACHINE, and TRANSPORT virtual networks to exit the OUTSIDE interface using source network address translation (NAT) execute the following:
```
[edit]
vyos@myfw# set nat source rule 900 outbound-interface eth0
[edit]
vyos@myfw# set nat source rule 900 source address 172.19.0.0/16
[edit]
vyos@myfw# set nat source rule 900 translation address masquerade
[edit]
vyos@myfw# show nat source
+rule 900 {
+    outbound-interface eth0
+    source {
+        address 172.19.0.0/16
+    }
+    translation {
+        address masquerade
+    }
+}
[edit]
vyos@myfw# commit
[edit]
vyos@myfw# save
Saving configuration to '/config/config.boot'...
Done
[edit]

###Layer Three; Vyos Router

![](https://cloud.githubusercontent.com/assets/7966126/6436487/5eb9584c-c065-11e4-874a-5fac9188015a.jpg)
RHarmonson
