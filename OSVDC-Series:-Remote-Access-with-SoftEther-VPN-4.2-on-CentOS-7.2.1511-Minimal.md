# [VERYROUGHDRAFT]OSVDC: Remote Access with SoftEther VPN 4.2 on CentOS 7.2.1511 Minimal

>The purpose of SoftEther Project is to distribute SoftEther VPN, to conduct development of SoftEther VPN continuously, to promote academic researches around SoftEther VPN, and to support users of SoftEther VPN on the forum. The project is at University of Tsukuba, Japan, and constituted by student-members of the University.

Source: `https://www.softether.org/9-about`

##CentOS 7.2.1511 Minimal x86_64
Complete a base operating system build to your preference or you can follow my guide found here:
```
https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide
```

##Install Requirements

>The following software and libraries are required to install VPN Server to a Linux operating system. Check that the following software and libraries are installed to the system and are enabled. (If the recommended environment distribution is installed using the method specified in 7.3.1, these libraries are also installed.)

* gcc software
* binutils software
* tar, gzip or other software for extracting package files
* chkconfig system utility
* cat, cp or other basic file operation utility
* EUC-JP, UTF-8 or other code page table for use in a Japanese language environment
* libc (glibc) library
* zlib library
* openssl library
* readline library
* ncurses library
* pthread library

To meet the make requirements, install the following packages:
```
# yum install gcc zlib-devel openssl-devel readline-devel ncurses-devel
```

Results
```
Dependencies Resolved

================================================================================
 Package                 Arch       Version                   Repository   Size
================================================================================
Installing:
 gcc                     x86_64     4.8.5-4.el7               base         16 M
 ncurses-devel           x86_64     5.9-13.20130511.el7       base        713 k
 openssl-devel           x86_64     1:1.0.1e-51.el7_2.5       updates     1.2 M
 readline-devel          x86_64     6.2-9.el7                 base        138 k
 zlib-devel              x86_64     1.2.7-15.el7              base         50 k
Installing for dependencies:
 cpp                     x86_64     4.8.5-4.el7               base        5.9 M
 glibc-devel             x86_64     2.17-106.el7_2.8          updates     1.0 M
 glibc-headers           x86_64     2.17-106.el7_2.8          updates     663 k
 kernel-headers          x86_64     3.10.0-327.28.2.el7       updates     3.2 M
 keyutils-libs-devel     x86_64     1.5.8-3.el7               base         37 k
 krb5-devel              x86_64     1.13.2-12.el7_2           updates     649 k
 libcom_err-devel        x86_64     1.42.9-7.el7              base         30 k
 libmpc                  x86_64     1.0.1-3.el7               base         51 k
 libselinux-devel        x86_64     2.2.2-6.el7               base        174 k
 libsepol-devel          x86_64     2.1.9-3.el7               base         71 k
 libverto-devel          x86_64     0.2.5-4.el7               base         12 k
 mpfr                    x86_64     3.1.1-4.el7               base        203 k
 pcre-devel              x86_64     8.32-15.el7_2.1           updates     479 k

Transaction Summary
================================================================================
Install  5 Packages (+13 Dependent packages)

Total download size: 31 M
Installed size: 67 M
Is this ok [y/d/N]:
```

##SELinux

Prior to installation and testing, I updated `/etc/selinux/config` from `enforcing` to `permissive`. After testing, I set back to `enforcing`. No problem so far. *knock-on-wood*. It may have been an unnecessary step.

##Firewall
If you followed my Centos 7 1511 Minimal guide, firewalld was ripped out and the iptables-services package was installed. If not, revise the script below as necessary. The primary change to my default iptables filter is the addition of `iptables -I INPUT -p tcp --dport 443 -j ACCEPT`. This assumes you will be using the SoftEther VPN client and port 443. Otherwise, you will need to open the ports as required by the client you select, e.g. OpenVPN.

Create file, `vi softether.fw`

```
#!/bin/bash
# Set default chain policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Accept on localhost
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow established sessions to receive traffic
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

#Permit ICMP Echo (OPTIONAL)
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Accept incoming SSH
iptables -I INPUT -p tcp --dport 22 -j ACCEPT

# Accept incoming HTTPS for SoftEther
iptables -I INPUT -p tcp --dport 443 -j ACCEPT

# Save Changes
service iptables save

# Service
systemctl restart iptables
systemctl status iptables
```

Set the file to executable using `chmod +x default.fw` then execute `./softether.fw`. Review the change using `iptables -L -n -v`.

##Download SoftEther
Using a browser, go to `http://www.softether-download.com/files/softether/` and locate the version of the product to install. Copy or type the link location as follows to download using curl.

```
# curl -O http://www.softether-download.com/files/softether/v4.20-9608-rtm-2016.04.17-tree/Linux/SoftEther_VPN_Server/64bit_-_Intel_x64_or_AMD64/softether-vpnserver-v4.20-9608-rtm-2016.04.17-linux-x64-64bit.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 6117k  100 6117k    0     0   451k      0  0:00:13  0:00:13 --:--:--  726k
```

##Unpack SoftEther
Unpack the archive using tar.

```
[root@sev ~]# tar xzvf softether-vpnserver-v4.20-9608-rtm-2016.04.17-linux-x64-64bit.tar.gz -C /usr/local/
vpnserver/
vpnserver/Makefile
vpnserver/.install.sh
vpnserver/ReadMeFirst_License.txt
vpnserver/Authors.txt
vpnserver/ReadMeFirst_Important_Notices_ja.txt
vpnserver/ReadMeFirst_Important_Notices_en.txt
vpnserver/ReadMeFirst_Important_Notices_cn.txt
vpnserver/code/
vpnserver/code/vpnserver.a
vpnserver/code/vpncmd.a
vpnserver/lib/
vpnserver/lib/libcharset.a
vpnserver/lib/libcrypto.a
vpnserver/lib/libedit.a
vpnserver/lib/libiconv.a
vpnserver/lib/libintelaes.a
vpnserver/lib/libncurses.a
vpnserver/lib/libssl.a
vpnserver/lib/libz.a
vpnserver/lib/License.txt
vpnserver/hamcore.se2
```

##Compile SoftEther
Time to compile or make SoftEther. 
```
# cd /usr/local/vpnserver
# make
```

Results

```
make[1]: Entering directory `/usr/local/vpnserver'
Preparing SoftEther VPN Server...
ranlib lib/libcharset.a
ranlib lib/libcrypto.a
ranlib lib/libedit.a
ranlib lib/libiconv.a
ranlib lib/libintelaes.a
ranlib lib/libncurses.a
ranlib lib/libssl.a
ranlib lib/libz.a
ranlib code/vpnserver.a
gcc code/vpnserver.a -O2 -fsigned-char -pthread -m64 -lm -ldl -lrt -lpthread -L./ lib/libssl.a lib/libcrypto.a lib/libiconv.a lib/libcharset.a lib/libedit.a lib/libncurses.a lib/libz.a lib/libintelaes.a -o vpnserver
ranlib code/vpncmd.a
gcc code/vpncmd.a -O2 -fsigned-char -pthread -m64 -lm -ldl -lrt -lpthread -L./ lib/libssl.a lib/libcrypto.a lib/libiconv.a lib/libcharset.a lib/libedit.a lib/libncurses.a lib/libz.a lib/libintelaes.a -o vpncmd
./vpncmd /tool /cmd:Check
vpncmd command - SoftEther VPN Command Line Management Utility
SoftEther VPN Command Line Management Utility (vpncmd command)
Version 4.20 Build 9608   (English)
Compiled 2016/04/17 21:59:35 by yagi at pc30
Copyright (c) SoftEther VPN Project. All Rights Reserved.

VPN Tools has been launched. By inputting HELP, you can view a list of the commands that can be used.

VPN Tools>Check
Check command - Check whether SoftEther VPN Operation is Possible
---------------------------------------------------
SoftEther VPN Operation Environment Check Tool

Copyright (c) SoftEther VPN Project.
All Rights Reserved.

If this operation environment check tool is run on a system and that system passes, it is most likely that SoftEther VPN software can operate on that system. This check may take a while. Please wait...

Checking 'Kernel System'...
              Pass
Checking 'Memory Operation System'...
              Pass
Checking 'ANSI / Unicode string processing system'...
              Pass
Checking 'File system'...
              Pass
Checking 'Thread processing system'...
              Pass
Checking 'Network system'...
              Pass

All checks passed. It is most likely that SoftEther VPN Server / Bridge can operate normally on this system.

The command completed successfully.


--------------------------------------------------------------------
The preparation of SoftEther VPN Server is completed !


*** How to switch the display language of the SoftEther VPN Server Service ***
SoftEther VPN Server supports the following languages:
  - Japanese
  - English
  - Simplified Chinese

You can choose your prefered language of SoftEther VPN Server at any time.
To switch the current language, open and edit the 'lang.config' file.


*** How to start the SoftEther VPN Server Service ***

Please execute './vpnserver start' to run the SoftEther VPN Server Background Service.
And please execute './vpncmd' to run the SoftEther VPN Command-Line Utility to configure SoftEther VPN Server.
Of course, you can use the VPN Server Manager GUI Application for Windows on the other Windows PC in order to configure the SoftEther VPN Server remotely.
--------------------------------------------------------------------

make[1]: Leaving directory `/usr/local/vpnserver'
```

##Start SoftEther
Verify vpnserver operations before continuing by starting SoftEther from command-line.
```
# cd /usr/local/vpnserver
# ./vpnserver start
```

To close the vpnserver, execute `./vpnserver close`.

##Permissions

Update file permissions to something a bit more sane.

```
[root@sev ~]
# chown -R root:root /usr/local/vpnserver  
# cd /usr/local/vpnserver/  
# chmod -R 600 *  
# chmod 700 vpncmd  
# chmod 700 vpnserver 
```

##Create systemd Script

Create a systemd script to auto-start/stop SoftEther.

```
# vi /etc/systemd/system/softether.service
```

```
[Unit]
Description=SoftEther VPN Server  
After=network.target auditd.service  
ConditionPathExists=!/usr/local/vpnserver/do_not_run

[Service]
Type=forking  
EnvironmentFile=-/usr/local/vpnserver  
ExecStart=/usr/local/vpnserver/vpnserver start  
ExecStop=/usr/local/vpnserver/vpnserver stop  
KillMode=process  
Restart=on-failure

# Hardening
PrivateTmp=yes  
ProtectHome=yes  
ProtectSystem=full  
ReadOnlyDirectories=/  
ReadWriteDirectories=-/usr/local/vpnserver  
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_NET_BROADCAST CAP_NET_RAW CAP_SYS_NICE CAP_SYS_ADMIN CAP_SETUID

[Install]
WantedBy=multi-user.target
```

Also, enable and start the service.

```
# systemctl enable vpnserver
# systemctl start vpnserver
```


##Configure SoftEther
Next step is to use vpncmd command-line or the SoftEther VPN Server Manager for Windows to configure SoftEther. There are some very good documents at softether.org web site. Using the URL below, determine your topography and configure.

```
https://www.softether.org/4-docs/2-howto
```

I would advise looking at Remote Access to LAN for most folks.
```
https://www.softether.org/4-docs/2-howto/1.VPN_for_On-premise/2.Remote_Access_VPN_to_LAN
```

##SoftEther Client

The Windows client works very well and requires little configuration outside of providing the correct host name or IP address, port, and credentials. It's interface, route, and DNS setup is painless. **However**, the Linux client is not seamless and SoftEther VPN Project provides no instruction or guidance whatsoever.

What follows are my notes. They are useful to understand the basic process, but my intent is to create a script to automate the process and provide a cleaner result. If your intent is to use SoftEther VPN as a point-point solution, a systemd script like https://github.com/SoftEtherVPN/SoftEtherVPN/pull/180/commits/525348b6d168ced42d8e723033bd2084f6a1eea6 would be ideal. Check back for updates.

###Build & Setup

1. Download
1. Unarchive using `tar xzvf`s
1. `make` from source
1. Set permissions as appropriate
1. Move directory vpnclient to /usr/local/vpnclient
1. Execute /usr/local/vpnclient/vpnclient start
1. Execute /usr/local/vpnclient/vpncmd
1. Connect to local host, 127.0.0.1
1. Agree to the license agreement
1. `NicCreate` to create SoftEther VPN interface
1. `AccountCreate` to define the connection settings
1. `AccountStartupSet` set the default account to connect on start of vpnclient
1. `exit`

###Client Connection

To connect, the process is as follows:

1. Start SoftEther client using `/usr/local/vpnclient/vpnclient start`
1. Create static route to SoftEther VPN server via the default gateway interface
1. Delete the default route
1. Assign an IP address to the vpnclient NIC within the same subnet of the 
1. Create a new default route to SoftEther VPN Server interface's gateway
1. Update resolv.conf for name resolution (optional)

To disconnect, stop vpnclient which breaks and removes the configured SoftEther VPN client interface and VPN server gateway then re-establish the original routing tables (and reslolv.conf).

In the script below:
* ip = vpnserver Internet IP address to DNAT (firewall)
* nicdev = workstation physical interface
* nicgw = workstation normal default gateway interface
* sedev = vpnclient interface
* seip = vpnclient interface IP address
* semask = vpnclient interface subnet mask
* segw = vpnserver interface IP address and (local/bridge) gateway
* sesuf = vpnclient suffix search order
* sedns = vpnclient DNS

```
#!/bin/bash

host=myhost.mydomain.com
ip=`dig +short $host`
nicdev=enp1s0
nicgw=192.168.2.254
sedev=vpn_sev0
seip=192.168.1.240
semask=255.255.255.0
segw=192.168.1.254
sedom=suffix.net
sedns=192.168.2.11

if [[ $1 == "start" ]]; then
    /usr/local/vpnclient/vpnclient start
    sleep .5
    ip route add $ip via $nicgw dev $nicdev proto static
    sleep .5
    ip route del default
    sleep .5
    ifconfig vpn_sev0 $seip netmask $semask
    sleep .5
    ip route add default via $segw dev $sedev
    sleep .5
    rm -f /etc/resolv.conf
    sleep .5
    echo "# Generated for SoftEther VPN Client" > /etc/resolv.conf
    echo "search $sedom" >> /etc/resolv.conf
    echo "nameserver $sedns" >> /etc/resolv.conf
    echo "***** SoftEther VPN Client Interface *****"
    ifconfig vpn_sev0
    echo " "
    echo "***** Routes *****"
    route -n
    echo " "
    echo "***** resolv.conf *****"
    cat /etc/resolv.conf
elif [[ $1 == "stop" ]]; then
    /usr/local/vpnclient/vpnclient stop
    sleep .5
    ip route add default via $nicgw dev $nicdev
    sleep .5
    ip route del $ip
    sleep .5
    rm -f /etc/resolv.conf
    sleep .5
    ln -s /var/run/NetworkManager/resolv.conf
    echo "***** Routes *****"
    route -n
    echo " "
    echo "***** resolv.conf ****"
    cat /etc/resolv.conf
    echo " "
else
    echo "Please use ./vpn start or ./vpn stop!"
fi
```

In theory, DHCP could accomplish much of the configuration above. Right? That is the case using the Windows SoftEther VPN Client and dnsmasq on the Linux SoftEther VPN Server. My experience with DHCP, Fedora 24 Workstation, and the SoftEther VPN Client differed. I will experiment further with special attention to NetworkManager (PITA!).

###DNS  <-- need to review

The simplest method is to update /etc/resolv.conf to use the desired DNS and restore the original settings when done. Another option is to use `dnsmasq` but on Fedora 24, you first need to tell *evil* NetworkManager in /etc/NetworkManager/NetworkManger.conf in its "main" stanza dns=none (from memory so .. check). Using dnsmasq permits creating forwarders to google and conditional forwarders for your lab at home. Heck, you could even configure a static DHCP IP address for your vpn_sev0 interface. dnsmasq is darn nifty.

If using dnsmasq, tell NetworkManger to leave it alone as described above, update resolv.conf to use 127.0.0.1, `systemctl enable dnsmasq`.

##oVirt & Promiscuous Mode

The SoftEther project page calls out that running the SoftEther host's network interface in promiscuous mode will improve performance. I have not validated the statement. If using oVirt, you have a bit of work to permit a oVirt guest to use promiscuous mode.

First, install "vdsm-hook-macspoof" package on each Compute host.

```
[root@node1 ~]# yum install vdsm-hook-macspoof
```

Results

```
Dependencies Resolved

================================================================================
 Package                Arch       Version             Repository          Size
================================================================================
Installing:
 vdsm-hook-macspoof     noarch     4.17.32-1.el7       centos-ovirt36      21 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 21 k
Installed size: 5.1 k
Is this ok [y/d/N]: y
```

Second, update the hosted engine to have a user defined property for oVirt guests.

```
Using username "root".
root@eng's password:
Last login: Thu Aug 11 05:20:58 2016
[root@eng ~]# sudo engine-config -s "UserDefinedVMProperties=macspoof=^(true|false)$"
Please select a version:
1. 3.0
2. 3.1
3. 3.2
4. 3.3
5. 3.4
6. 3.5
7. 3.6
7
[root@eng ~]#
```

Lastly, restart the hosted engine.

***