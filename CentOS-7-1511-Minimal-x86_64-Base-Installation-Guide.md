#CentOS 7 1511 Minimal x86_64 Base Installation Guide
Revised: April 3, 2016

The purpose of this guide is provide the steps to install and configure a standardized CentOS 7 build 1511 aka Red Hat Enterprise Linux (RHEL) 7.2 Minimal x86_64 base operating system.

Current CentOS-7 Release Notes can be found at `https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7`.

CentOS FAQ can be found at `http://wiki.centos.org/FAQ/CentOS7`.

**Base CentOS Installation Task Overview**

* Obtain media
* Installation
* Hostname
* Network
* Time zone
* Time & Date
* Network Time
* EPEL
* Update

##Obtain Media
If you are new to Linux or new to CentOS minimal installations, I would advise reviewing all the information at the URL below. For this article, I am using x86_64 version, also, known as 64 bit.

Download: http://wiki.centos.org/Download

##Installation
Boot from media and, generally, accept the defaults. You have an opportunity to provide time zone, a host name, configure network interfaces, provide DNS IP addresses, domain search, etc. If configured at this point, the installation script automatically configures the resulting installation using these settings. It is a time saver, however, I am going to assume these settings have not been set or changes will be needed.

***
**Note:**

During installation and under "Installation Source" you have an option or button "Verify" to run a "Media Verification." If this is your first use of the media, I advise using this feature. Nothing worse then losing hours due to corrupted installation media. If you have previously verified the media at its current storage location, you can skip verification.
***

##Host Name

View current host name

```
[root@localhost ~]# hostnamectl
   Static hostname: localhost.localdomain
         Icon name: computer-desktop
           Chassis: desktop
        Machine ID: b2dc04fb1430417cad1042a40ac5189f
           Boot ID: daaed889abfa4b45ad4120d25ff493d8
  Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 3.10.0-327.el7.x86_64
      Architecture: x86-64
```

Set the hostname

```
[root@localhost ~]# hostnamectl set-hostname myhost.mydomain.net

```

Results with

```
[root@localhost ~]# hostnamectl
   Static hostname: myhost.mydomain.net
         Icon name: computer-desktop
           Chassis: desktop
        Machine ID: b2dc04fb1430417cad1042a40ac5189f
           Boot ID: daaed889abfa4b45ad4120d25ff493d8
  Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 3.10.0-327.el7.x86_64
      Architecture: x86-64
```

##Network
###Network Manager

Red Hat has been changing how networking is configured and managed with an emphasis on the use of Network Manager. Network Manager is installed and in use by default on CentOS 7. Configure using either `nmtui` or `nmcli`. `nmtui` has a very intuitive interface but `nmcli` is useful for scripting.

If you have multiple interfaces, connect an Ethernet cable to the desired port, then execute `ip addr` to identify the interface. If using DHCP, it will show an IP address assigned. If not using DHCP, you should see 'up' status. Execute `nmtui` and "Edit" the interface then using `nmtui`, again, to "Activate".

###Hand Crafting `ifcfg` Files

For servers, I generally create ifcfg files for interfaces versus using Network Manager. In fact, I remove Network Manager on minimal installations. By default, the CentOS installation will have created ifcfg for detected interfaces, so the first step is to backup the original files with the exception of `ifcfg-lo` which will remain unmodified. All files starting with "ifcfg" will be processed at start of the network service unless appending `*.orig`.

**View Interfaces**

Connect the interface to be configured and use `ip addr` identify the 'up' interface.

For example

```
[root@localhost ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 0c:c4:7a:43:13:ee brd ff:ff:ff:ff:ff:ff
3: eno2: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 0c:c4:7a:43:13:ef brd ff:ff:ff:ff:ff:ff
4: enp6s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:15:17:19:3d:6e brd ff:ff:ff:ff:ff:ff
5: enp6s0f1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc pfifo_fast state DOWN qlen 1000
    link/ether 00:15:17:19:3d:6f brd ff:ff:ff:ff:ff:ff
6: enp1s0f4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 00:07:43:33:87:10 brd ff:ff:ff:ff:ff:ff
7: enp1s0f4d1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 00:07:43:33:87:18 brd ff:ff:ff:ff:ff:ff
```

Note interface enp6s0f0 is in an `UP` state. This is the interface to be configured.

**Configure Interface**

Create and edit a configuration file using `vi /etc/sysconfig/network-scripts/ifcfg-enp6s0f0` and replace the values given in the example below with yours; IPADDR, PREFIX, GATEWAY, and DNS#.

```
DEVICE=enp6s0f0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.1.1
PREFIX=24
GATEWAY=192.168.1.254
DEFROUTE=yes
DNS1=8.8.8.8
DNS2=8.8.4.4
DOMAIN=mydomain.net
PEERDNS=yes
```

After saving the ifcfg file, restart network services.

```
# systemctl restart network
```

Results with

```
[root@localhost ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
    link/ether 0c:c4:7a:43:13:ee brd ff:ff:ff:ff:ff:ff
3: eno2: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
    link/ether 0c:c4:7a:43:13:ef brd ff:ff:ff:ff:ff:ff
4: enp6s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 00:15:17:19:3d:6e brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.1/24 brd 192.168.1.255 scope global enp6s0f0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:17ff:fe19:3d6e/64 scope link
       valid_lft forever preferred_lft forever
5: enp6s0f1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
    link/ether 00:15:17:19:3d:6f brd ff:ff:ff:ff:ff:ff
6: enp1s0f4: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
    link/ether 00:07:43:33:87:10 brd ff:ff:ff:ff:ff:ff
7: enp1s0f4d1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
    link/ether 00:07:43:33:87:18 brd ff:ff:ff:ff:ff:ff
```

Also, resolv.conf has been updated to reflect DNS1, DNS2, and DOMAIN.

```
[root@localhost network-scripts]# cat /etc/resolv.conf
# Generated by NetworkManager
search mydomain.net
nameserver 8.8.8.8
nameserver 8.8.4.4
```

***
**Notes**

1. `NM_MANAGED=no` disables Network Manager for an interface, if using Network Manager
1. `IPV6INIT=no` disables IPv6 for an interface
1. `DEFROUTE=no` or `DEFROUTE=yes` excludes or sets an interface as the default route, respectively, if using Network Manager
1. `PEERDNS=yes` adds the interface's DNS settings to the `/etc/resolv.conf`
1. `NETMASK` is an alternative to `PREFIX`

***

Additional interfaces if needed have a much simpler configuration.

```
[root@localhost ~]# vi /etc/sysconfig/network-scripts/ifcfg-enp1s0f4
DEVICE=enp1s0f4
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.2.1
DEFROUTE=no
PREFIX=24
```

If using bonds, bridges, or teams, details can be found here:

```
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/index.html
```

Reference

```
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/ch-Network_Interfaces.html#s1-networkscripts-files
```

###Network Testing

Use ping to verify basic interface, routing, and name resolution operation.
```
[root@localhost ~]# ping www.google.com -c 5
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

###Remove Network Manager

Begin by stopping and disabling NetworkManager

```
[root@myhost ~]# systemctl stop NetworkManager
[root@myhost ~]# systemctl disable NetworkManager
Removed symlink /etc/systemd/system/multi-user.target.wants/NetworkManager.service.
Removed symlink /etc/systemd/system/dbus-org.freedesktop.NetworkManager.service.
Removed symlink /etc/systemd/system/dbus-org.freedesktop.nm-dispatcher.service.
```

Now remove NetworkManager

```
[root@myhost ~]# yum remove NetworkManager
```

Results with

```
================================================================================
 Package                 Arch        Version                Repository     Size
================================================================================
Removing:
 NetworkManager          x86_64      1:1.0.6-29.el7_2       @updates      9.1 M
Removing for dependencies:
 NetworkManager-tui      x86_64      1:1.0.6-29.el7_2       @updates      254 k

Transaction Summary
================================================================================
Remove  1 Package (+1 Dependent package)

Installed size: 9.4 M
```

###Disable IPv6

I don't use IPv6, so until such time as I need it, I disable it. Besides, it is just as easy to re-enable as it is to disable.

View IPv6 Settings using `systcl -a`

```
[root@myhost ~]# sysctl -a | grep -i ipv6.conf.*.disable_ipv6
net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.default.disable_ipv6 = 0
net.ipv6.conf.eno1.disable_ipv6 = 0
net.ipv6.conf.eno2.disable_ipv6 = 0
net.ipv6.conf.enp1s0f4.disable_ipv6 = 0
net.ipv6.conf.enp1s0f4d1.disable_ipv6 = 0
net.ipv6.conf.enp6s0f0.disable_ipv6 = 0
net.ipv6.conf.enp6s0f1.disable_ipv6 = 0
net.ipv6.conf.lo.disable_ipv6 = 0
```

Note the value of "0" means the feature is not enabled. Enable "all" and "default" to ensure no interfacees uses IPv6.

Edit `vi /etc/sysctl.conf` which will have no entries. We will add and enable all.disable and default.disable for IPv6.

Results with

```
[root@myhost ~]# vi /etc/sysctl.conf
[root@myhost ~]# cat /etc/sysctl.conf
# System default settings live in /usr/lib/sysctl.d/00-system.conf.
# To override those settings, enter new settings here, or in an /etc/sysctl.d/<name>.conf file
#
# For more information, see sysctl.conf(5) and sysctl.d(5).
net.ipv6.conf.all.disable_ipv6=1
net.ipv6.conf.default.disable_ipv6=1
```

At this point, you can reboot or use `sysctl` to load the updated /etc/sysctl.conf.

```
[root@myhost ~]# sysctl --load=/etc/sysctl.conf
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
[root@myhost ~]# sysctl -a | grep -i ipv6.conf.*.disable_ipv6
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.eno1.disable_ipv6 = 1
net.ipv6.conf.eno2.disable_ipv6 = 1
net.ipv6.conf.enp1s0f4.disable_ipv6 = 1
net.ipv6.conf.enp1s0f4d1.disable_ipv6 = 1
net.ipv6.conf.enp6s0f0.disable_ipv6 = 1
net.ipv6.conf.enp6s0f1.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

##Time zone

After installation, the default time zone is America/New_York. CentOS 7 uses `timedatectl` to manage time and date related settings.

Check current settings using `timedatectl`

```
[root@myhost ~]# timedatectl
      Local time: Fri 2016-04-01 18:01:44 EDT
  Universal time: Fri 2016-04-01 22:01:44 UTC
        RTC time: Fri 2016-04-01 22:01:43
       Time zone: America/New_York (EDT, -0400)
     NTP enabled: n/a
NTP synchronized: no
 RTC in local TZ: no
      DST active: yes
 Last DST change: DST began at
                  Sun 2016-03-13 01:59:59 EST
                  Sun 2016-03-13 03:00:00 EDT
 Next DST change: DST ends (the clock jumps one hour backwards) at
                  Sun 2016-11-06 01:59:59 EDT
                  Sun 2016-11-06 01:00:00 EST
```

Find your time zone
```
[root@myhost ~]# timedatectl list-timezones | grep -i angeles
America/Los_Angeles
```

Set your time zone
```
[root@myhost ~]# timedatectl set-timezone America/Los_Angeles
```

Results
```
[root@myhost ~]# timedatectl
      Local time: Fri 2016-04-01 15:08:10 PDT
  Universal time: Fri 2016-04-01 22:08:10 UTC
        RTC time: Fri 2016-04-01 22:08:10
       Time zone: America/Los_Angeles (PDT, -0700)
     NTP enabled: n/a
NTP synchronized: no
 RTC in local TZ: no
      DST active: yes
 Last DST change: DST began at
                  Sun 2016-03-13 01:59:59 PST
                  Sun 2016-03-13 03:00:00 PDT
 Next DST change: DST ends (the clock jumps one hour backwards) at
                  Sun 2016-11-06 01:59:59 PDT
                  Sun 2016-11-06 01:00:00 PST
```

References:
```
http://www.server-world.info/en/note?os=CentOS_7&p=timezone
```

##Time & Date

View the current date and time using `date`.

Set the current date using `date 0402174816` where 0402174816 is MMDDhhmmYY using the local time zone as set in the above section titled "Time Zone." The result is `Sat Apr  2 17:48:12 PDT 2016`.

##Network Time
Time synchronization can play a big role in kerberos authentication and other services.

Install NTP package:
```
[root@myhost ~]# yum install ntp
```

Results with
```
================================================================================
 Package              Arch        Version                       Repository
                                                                           Size
================================================================================
Installing:
 ntp                  x86_64      4.2.6p5-22.el7.centos         base      543 k
Installing for dependencies:
 autogen-libopts      x86_64      5.18-5.el7                    base       66 k
 ntpdate              x86_64      4.2.6p5-22.el7.centos         base       84 k

Transaction Summary
================================================================================
Install  1 Package (+2 Dependent packages)

Total download size: 693 k
Installed size: 1.6 M
Is this ok [y/d/N]: 
```

Configure NTP

You can either accept the exising NTP servers or update them to your preference. Generally, I use my own time source.
```
[root@myhost ~]# vi /etc/ntp.conf
```

Comment out the existing lines with "server" then add one line for your preferred time source(s). For the example below, I have commented out CentOS NTP hosts and using the United Stated pool from ntp.org.
```
server 0.us.pool.ntp.org iburst
server 1.us.pool.ntp.org iburst
server 2.us.pool.ntp.org iburst
server 3.us.pool.ntp.org iburst
```

Enable NTP
```
[root@myhost ~]# systemctl enable ntpd
Created symlink from /etc/systemd/system/multi-user.target.wants/ntpd.service to /usr/lib/systemd/system/ntpd.service.

```

Start NTP
```
[root@myhost ~]# systemctl start ntpd
```

Test NTP
```
[root@myhost ~]# ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
+repos.lax-noc.c 206.117.25.20    2 u    1   64    3   35.075   -1.010   0.736
-leeloo.scurvyne 173.162.192.156  2 u   58   64    1  128.067    9.418   1.970
*ntp.newfxlabs.c 128.9.176.30     2 u    3   64    3   33.694   -0.570   0.562
+104.131.53.252  209.51.161.238   2 u    1   64    3  121.707   -5.403   2.224
```

##EPEL
EPEL repository is optional. The installation steps are as follows:
* Install the repository's key, so the package can be verified and trusted.
* Install the repository package for your distribution.
* Configure, if desired, the repository configuration files found `/etc/yum.repos.d`.

For CentOS 7 64 bit
```
# rpm --import https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-7
# rpm -ivh http://mirror.sfo12.us.leaseweb.net/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
```

Results with
```
[root@myhost ~]# rpm --import https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-7
[root@myhost ~]# rpm -ivh http://mirror.sfo12.us.leaseweb.net/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
Retrieving http://mirror.sfo12.us.leaseweb.net/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
Preparing...                          ################################# [100%]
Updating / installing...
   1:epel-release-7-5                 ################################# [100%]
```

Once installed, you can use the default settings; EPEL base is enabled.

##Update
Update CentOS. Note the example below is from a host without the EPEL Repo installed, thus no references to EPEL's repository.
```
# yum update -y; reboot
```

Results with:
```

================================================================================
 Package                    Arch     Version                    Repository
                                                                           Size
================================================================================
Installing:
 kernel                     x86_64   3.10.0-327.13.1.el7        updates    33 M
Updating:
 avahi-autoipd              x86_64   0.6.31-15.el7_2.1          updates    39 k
 avahi-libs                 x86_64   0.6.31-15.el7_2.1          updates    61 k
 bind-libs-lite             x86_64   32:9.9.4-29.el7_2.3        updates   724 k
 bind-license               noarch   32:9.9.4-29.el7_2.3        updates    82 k
 ca-certificates            noarch   2015.2.6-70.1.el7_2        updates   428 k
 coreutils                  x86_64   8.22-15.el7_2.1            updates   3.2 M
 cronie                     x86_64   1.4.11-14.el7_2.1          updates    90 k
 cronie-anacron             x86_64   1.4.11-14.el7_2.1          updates    35 k
 cyrus-sasl-lib             x86_64   2.1.26-20.el7_2            updates   155 k
 device-mapper              x86_64   7:1.02.107-5.el7_2.1       updates   252 k
 device-mapper-event        x86_64   7:1.02.107-5.el7_2.1       updates   167 k
 device-mapper-event-libs   x86_64   7:1.02.107-5.el7_2.1       updates   169 k
 device-mapper-libs         x86_64   7:1.02.107-5.el7_2.1       updates   304 k
 dracut                     x86_64   033-360.el7_2              updates   311 k
 dracut-config-rescue       x86_64   033-360.el7_2              updates    49 k
 dracut-network             x86_64   033-360.el7_2              updates    90 k
 glibc                      x86_64   2.17-106.el7_2.4           updates   3.6 M
 glibc-common               x86_64   2.17-106.el7_2.4           updates    11 M
 gmp                        x86_64   1:6.0.0-12.el7_1           updates   280 k
 gnutls                     x86_64   3.3.8-14.el7_2             updates   662 k
 grub2                      x86_64   1:2.02-0.34.el7.centos     updates   1.5 M
 grub2-tools                x86_64   1:2.02-0.34.el7.centos     updates   3.3 M
 initscripts                x86_64   9.49.30-1.el7_2.2          updates   429 k
 kernel-tools               x86_64   3.10.0-327.13.1.el7        updates   2.4 M
 kernel-tools-libs          x86_64   3.10.0-327.13.1.el7        updates   2.3 M
 kexec-tools                x86_64   2.0.7-38.el7_2.1           updates   306 k
 kpartx                     x86_64   0.4.9-85.el7_2.1           updates    59 k
 krb5-libs                  x86_64   1.13.2-12.el7_2            updates   843 k
 libblkid                   x86_64   2.23.2-26.el7_2.2          updates   166 k
 libgudev1                  x86_64   219-19.el7_2.7             updates    65 k
 libmount                   x86_64   2.23.2-26.el7_2.2          updates   169 k
 libssh2                    x86_64   1.4.3-10.el7_2.1           updates   134 k
 libuuid                    x86_64   2.23.2-26.el7_2.2          updates    74 k
 libxml2                    x86_64   2.9.1-6.el7_2.2            updates   666 k
 logrotate                  x86_64   3.8.6-7.el7_2              updates    66 k
 lvm2                       x86_64   7:2.02.130-5.el7_2.1       updates   1.0 M
 lvm2-libs                  x86_64   7:2.02.130-5.el7_2.1       updates   872 k
 mariadb-libs               x86_64   1:5.5.47-1.el7_2           updates   755 k
 nss                        x86_64   3.19.1-19.el7_2            updates   852 k
 nss-sysinit                x86_64   3.19.1-19.el7_2            updates    54 k
 nss-tools                  x86_64   3.19.1-19.el7_2            updates   484 k
 nss-util                   x86_64   3.19.1-9.el7_2             updates    71 k
 numactl-libs               x86_64   2.0.9-6.el7_2              updates    29 k
 openldap                   x86_64   2.4.40-9.el7_2             updates   348 k
 openssh                    x86_64   6.6.1p1-25.el7_2           updates   435 k
 openssh-clients            x86_64   6.6.1p1-25.el7_2           updates   639 k
 openssh-server             x86_64   6.6.1p1-25.el7_2           updates   436 k
 openssl                    x86_64   1:1.0.1e-51.el7_2.4        updates   711 k
 openssl-libs               x86_64   1:1.0.1e-51.el7_2.4        updates   951 k
 polkit                     x86_64   0.112-6.el7_2              updates   166 k
 procps-ng                  x86_64   3.3.10-5.el7_2             updates   287 k
 python-perf                x86_64   3.10.0-327.13.1.el7        updates   2.4 M
 python-pyudev              noarch   0.15-7.el7_2.1             updates    54 k
 selinux-policy             noarch   3.13.1-60.el7_2.3          updates   375 k
 selinux-policy-targeted    noarch   3.13.1-60.el7_2.3          updates   3.9 M
 sudo                       x86_64   1.8.6p7-17.el7_2           updates   732 k
 systemd                    x86_64   219-19.el7_2.7             updates   5.1 M
 systemd-libs               x86_64   219-19.el7_2.7             updates   357 k
 systemd-sysv               x86_64   219-19.el7_2.7             updates    53 k
 tuned                      noarch   2.5.1-4.el7_2.3            updates   193 k
 tzdata                     noarch   2016c-1.el7                updates   437 k
 util-linux                 x86_64   2.23.2-26.el7_2.2          updates   1.9 M

Transaction Summary
================================================================================
Install   1 Package
Upgrade  62 Packages

Total download size: 91 M
```

## Done!

***
*Next Revision*

##Using iptables without firewalld

```
# systemctl disable firewalld
# systemctl stop firewalld
# yum remove firewalld
# yum install iptables-services
# systemctl enable iptables
# systemctl start iptables

Create [file]
---
# Set default chain policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Accept incoming SSH
iptables -I INPUT -p tcp --dport 22 -j ACCEPT

# Accept on localhost
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow established sessions to receive traffic
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
---end

# Save Changes
# iptables-save

# Service

# systemctl restart iptables
# systemctl status iptables
# iptables -L -v
# iptables-save > <filename>
```

To clear policies or flush `iptables -F`

***
