# (DRAFT) CentOS 7 Minimal x86_64 Base Installation Guide

The purpose of this guide is provide the steps to build a standardized CentOS 7 build 1503 aka Red Hat Enterprise Linux (RHEL) 7.1 Minimal x86_64 base operating system.

CentOS-7 (1503) Release Notes can be found HERE: `http://wiki.centos.org/Manuals/ReleaseNotes/CentOS7`

CentOS FAQ can be found HERE: `http://wiki.centos.org/FAQ/CentOS7`

Base CentOS Installation Task Overview
* Obtain media
* Virtual Machine Creation
* CentOS Installation
* Basic configuration

* Verify operation
* Time zone
* EPEL
* Virtual machine?
* Update

## Obtain media
If you are new to Linux or new to CentOS minimal installations, I would advise reviewing all the information at the URL below. Otherwise, scroll down and select the download URL under section 2. We will be using x86_64 version, also, known as 64 bit. The 32 bit version *should* work as well.

Download: http://wiki.centos.org/Download

## Virtual Machine Creation
After download of the installation ISO, create a new virtual machine specifying the following:
* CentOS 64 bit
* 1 CPU
* 1 GB RAM
* NAT (or Bridge) network adapter
* 20 GB, LSI Logic SAS, SCSI Disk

Note when creating a 'New Virtual Machine' in VMware Workstation 11 using 'Typical' will use the specifications above. If you have the resources available, increase CPU and RAM from 1 to 2 GB. Not a requirement. *Do not* enable the 'power-on' on completion.

In addition, customize hardware and remove the following:
* USB Controller
* Sound Card
* Printer

If you did not mount the CentOS 7 installation media during the creation of the virtual machine, do so before moving to the next step.

Next, use the "power-on to firmware" or BIOS feature to disable all unneeded devices. With VMware Workstation and ESXi, I disable Legacy Floppy A, then under 'Advanced' and 'I/O Device Configuration' disable all items:
* Serial ports
* Parallel port
* Floppy controller

Exit saving changes. After the power cycle, CentOS 7 installation should begin.

***
**Note:**

Selecting "Typical" installation method when creating a new virtual machine using VMware Workstation 11 (and ESXi 5.5?) will generate errors regarding missing packages. I suspect this is due to either using the "Minimal" media or changes from the initial release of CentOS 7 and CentOS 7 build 1503-1 which essentially RHEL 7.1. I prefer a bit more control over installations, thus I use "Custom" not "Typical." Do what you like.
***

## Installation
Boot from media and, generally, accept the defaults. You have an opportunity to provide time zone, a host name, configure network interfaces, provide DNS IPs, and domain search. If configured at this point, the installation script automatically configures the resulting installation using these settings. It is a time saver, however, I am going to assume these setting have not been set or changes will be needed.

***
**Note:**

During installationg and under "Installation Source" you have an option or button "Verify" to run a "Media Verification." If this is your first use of the media, I advise using this feature. Nothing worse then losing hours or days to corrupted installation media. If you have previously verified the media at its current storage location, you can, generally, safely skip verification.

## Basic configuration

### Network interface settings

To review you current active interfaces, execute `ip addr`. For example:

```
[root@2fcosrad7 ~]# cat ipaddr.txt
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno16777728: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:0c:29:ad:96:16 brd ff:ff:ff:ff:ff:ff
[root@2fcosrad7 ~]#
``

***
**Note:**

CentOS 7 no longer uses the naming convention previously used for network interfaces, e.g. eth0 or eth1. It now uses a designation as provided by the system BIOS. In the examples I give, eno16777728 is equivalent to what would have been interface eth0 with results with ifcfg-eno16777728 versus ifcfg-eth0.

Reference: `http://wiki.centos.org/FAQ/CentOS7#head-62d45421abea0220e3038796e3dd5315906fa493`
***

The default configuration for the network interface, eno16777728, is given below. Yours may have a different DEVICE and will have a different UUID.
```
[root@2fcosrad7 ~]# cat /etc/sysconfig/network-scripts/ifcfg-eno16777728
TYPE=Ethernet
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=eno16777728
UUID=05d5a7d5-f16e-4492-9ea1-fa46b7134a8a
DEVICE=eno16777728
ONBOOT=no
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_PRIVACY=no
[root@2fcosrad7 ~]#
```

If you desire to use DHCP, update ifcfg-eth0 using ONBOOT value from no to yes, save, then restart network services.
```
[root@localhost ~]# vi /etc/sysconfig/network-scripts/ifcfg-eno16777728
```
>
TYPE=Ethernet
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=eno16777728
UUID=05d5a7d5-f16e-4492-9ea1-fa46b7134a8a
DEVICE=eno16777728
ONBOOT=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_PRIVACY=no

Restart network service:

```
[root@2fcosrad7 ~]# service network restart
Restarting network (via systemctl):                        [  OK  ]
```

Results with the following:

```
[root@2fcosrad7 ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno16777728: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:0c:29:ad:96:16 brd ff:ff:ff:ff:ff:ff
    inet 172.16.1.136/24 brd 172.16.1.255 scope global dynamic eno16777728
       valid_lft 1626sec preferred_lft 1626sec
    inet6 fe80::20c:29ff:fead:9616/64 scope link
       valid_lft forever preferred_lft forever
```

If you are going to use a static IP address, then you will need to update ifcfg-eno6777728 appropriately. Note you may use `nmtui` instead which I will provide basic instructions to follow.

```
[root@2fcosrad7 ~]# vi /etc/sysconfig/network-scripts/ifcfg-eno16777728
```
>
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=eno16777728
UUID=05d5a7d5-f16e-4492-9ea1-fa46b7134a8a
DEVICE=eno16777728
ONBOOT=yes
DNS1=172.16.1.21
DOMAIN=2factor.net
IPADDR=172.16.1.25
PREFIX=24
GATEWAY=172.16.1.254
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_PRIVACY=no

Restart the network service

```
[root@2fcosrad7 ~]# service network restart
Restarting network (via systemctl):                        [  OK  ]

Results with

``
[root@2fcosrad7 ~]# ip addr
```

>
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno16777728: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:0c:29:ad:96:16 brd ff:ff:ff:ff:ff:ff
    inet 172.16.1.25/24 brd 172.16.1.255 scope global eno16777728
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fead:9616/64 scope link
       valid_lft forever preferred_lft forever

### Resolution settings
Configure DNS resolution settings. Current settings shown below are a result of using DHCP, initially. Your resolv.conf may differ.

```
[root@www ~]# cat /etc/resolv.conf
; generated by /sbin/dhclient-script
search localdomain
nameserver 192.168.113.254
```

Update resolv.conf using vi and provide DNS IP addresses and domain suffix search order.
```
[root@www ~]# cat /etc/resolv.conf
search subdom.mydomain.com mydomain.com
nameserver 8.8.8.8
nameserver 8.8.4.4
```

### Verifying operation
Use ping to verify basic interface, routing, and name resolution operation.
```
[root@www ~]# ping www.google.com -c 5
PING www.google.com (74.125.239.48) 56(84) bytes of data.
64 bytes from nuq04s19-in-f16.1e100.net (74.125.239.48): icmp_seq=1 ttl=128 time=9.83 ms
64 bytes from nuq04s19-in-f16.1e100.net (74.125.239.48): icmp_seq=2 ttl=128 time=9.05 ms
64 bytes from nuq04s19-in-f16.1e100.net (74.125.239.48): icmp_seq=3 ttl=128 time=13.4 ms
64 bytes from nuq04s19-in-f16.1e100.net (74.125.239.48): icmp_seq=4 ttl=128 time=8.40 ms
64 bytes from nuq04s19-in-f16.1e100.net (74.125.239.48): icmp_seq=5 ttl=128 time=8.25 ms

--- www.google.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4070ms
rtt min/avg/max/mdev = 8.256/9.808/13.490/1.924 ms
```

### Network Manager Text User Interface (nmtui)

For network interface and resolution settings, nmtui is an alternative to editing the configuration file by hand.

Alternatively, `nmtui` can be used to configure the network interface and DNS (/etc/resolv.conf)

* Execute nmtui

```
 [root@2fcosrad7 ~]# nmtui
```

```
		┌─┤ NetworkManager TUI ├──┐
		│                         │
		│ Please select an option │
		│                         │
		│ Edit a connection       │
		│ Activate a connection   │
		│ Set system hostname     │
		│                         │
		│ Quit                    │
		│                         │
		│                    <OK> │
		│                         │
		└─────────────────────────┘
```

* Select "Edit a connection"

```
		┌────────────────────────────────┐
		│                                │
		│ ┌──────────────────┐           │
		│ │ Ethernet       ↑ │ <Add>     │
		│ │   eno16777728  ▒ │           │
		│ │                ▒ │ <Edit...> │
		│ │                ▒ │           │
		│ │                ▒ │ <Delete>  │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▒ │           │
		│ │                ▮ │           │
		│ │                ↓ │ <Quit>    │
		│ └──────────────────┘           │
		│                                │
		└────────────────────────────────┘
```

* Update the connection with the appropriate settings. Note the use of CIDR notation after the Addresses, e.g. "/24", which will need be specified if sub- or super-netting.

		┌───────────────────────────┤ Edit Connection ├───────────────────────────┐
		│                                                                         │
		│         Profile name eno16777728_____________________________           │
		│               Device eno16777728 (00:0C:29:AD:96:16)_________           │
		│                                                                         │
		│ ═ ETHERNET                                                    <Show>    │
		│                                                                         │
		│ ╤ IPv4 CONFIGURATION <Manual>                                 <Hide>    │
		│ │          Addresses 172.16.1.25/24___________ <Remove>                 │
		│ │                    <Add...>                                           │
		│ │            Gateway 172.16.1.254_____________                          │
		│ │        DNS servers 172.16.1.21______________ <Remove>                 │
		│ │                    <Add...>                                           │
		│ │     Search domains 2factor.net______________ <Remove>                 │
		│ │                    <Add...>                                           │
		│ │                                                                       │
		│ │            Routing (No custom routes) <Edit...>                       │
		│ │ [ ] Never use this network for default route                          │
		│ │                                                                       │
		│ │ [ ] Require IPv4 addressing for this connection                       │
		│ └                                                                       │
		│                                                                         │
		│ ═ IPv6 CONFIGURATION <Automatic>                              <Show>    │
		│                                                                         │
		│ [X] Automatically connect                                               │
		│ [X] Available to all users                                              │
		│                                                                         │
		│                                                           <Cancel> <OK> │
		│                                                                         │
		│                                                                         │
		└─────────────────────────────────────────────────────────────────────────┘

* Select `<OK>` then restart the network service to apply the changes

```
[root@2fcosrad7 ~]# service network restart
Restarting network (via systemctl):                        [  OK  ]
```

Results with:

```
[root@2fcosrad7 ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno16777728: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:0c:29:ad:96:16 brd ff:ff:ff:ff:ff:ff
    inet 172.16.1.25/24 brd 172.16.1.255 scope global eno16777728
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fead:9616/64 scope link
       valid_lft forever preferred_lft forever
```
