#[DRAFT]Root Certificate Authority (PKI) with Dogtag 10.2 and CentOS 7.2 Minimal

Published: DRAFT

Article X of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

The purpose of this guide is to provide instructions on building an off-line Root Certificate Authority (CA) to issue Subordinate CA certificates. My specific use case is for use with FreeIPA, but it is applicable, generally, for any internal PKI implementation.

Why off-line? A Root CA should not be accessible and should be a carefully guarded asset. If an unauthorized individual obtained the Root CA private key, the PKI is comprimised. Best case, the PKI will need to be demolished, a new one built, and all certificates replaced. Depending on the size of your organization and the prevalence of certificates, could be a lengthy and costly endeavor.

##CentOS 7.2 Base Installation

Before beginning, complete a base installation of CentOS 7 (1511) aka 7.2 Minimal. It may be helpful to review my base build found at the URL below. Note the EPEL repository installation in the guide is optional.


```
https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide***LINK***
```

##oVirt Guest?
If following my "Open Source Virtual Data Center***LINK***" series and using oVirt, install the oVirt Guest Agent.

1. Install oVirt Repository `yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm`
1. Install agent `yum install ovirt-guest-agent-common`
1. Enable service `systemctl enable ovirt-guest-agent` (service is enabled on installation of the rpm)
1. Start service `systemctl start ovirt-guest-agent` (or reboot)

##Firewall
Unless you will be permitting access to Dogtag web services other management services, block all access except SSH.

Below outlines one strategy, but it is my personal preference.

###Remove firewalld
Begin by disabling and removing firewalld, then install iptables-services to save your work.

```
[root@c72ca ~]# systemctl stop firewalld
[root@c72ca ~]# systemctl disable firewalld
[root@c72ca ~]# yum remove firewalld
[root@c72ca ~]# yum install iptables-services
```

Create a file "default.fw" to execute and document our firewall policies. Once created either pipe into bash or chmod +x to execute `./default.fw`.

```
#!/bin/bash

#Clear existing policies
iptables -F

# Accept incoming SSH
iptables -I INPUT -p tcp --dport 22 -j ACCEPT

# Set default chain policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Accept on localhost
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow established sessions to receive traffic
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

#Save the changes
service iptables save

#Restart & Status
systemctl restart iptables
systemctl status iptables
iptables -L -v
```

Results

```
[root@c72ca ~]# ./default.fw 
iptables: Saving firewall rules to /etc/sysconfig/iptables:[  OK  ]
● iptables.service - IPv4 firewall with iptables
   Loaded: loaded (/usr/lib/systemd/system/iptables.service; disabled; vendor preset: disabled)
   Active: active (exited) since Tue 2016-07-19 13:33:38 PDT; 5ms ago
  Process: 11459 ExecStop=/usr/libexec/iptables/iptables.init stop (code=exited, status=0/SUCCESS)
  Process: 11510 ExecStart=/usr/libexec/iptables/iptables.init start (code=exited, status=0/SUCCESS)
 Main PID: 11510 (code=exited, status=0/SUCCESS)

Jul 19 13:33:38 c72ca.rhlab.net systemd[1]: Starting IPv4 firewall with i....
Jul 19 13:33:38 c72ca.rhlab.net iptables.init[11510]: iptables: Applying f...
Jul 19 13:33:38 c72ca.rhlab.net systemd[1]: Started IPv4 firewall with ip....
Hint: Some lines were ellipsized, use -l to show in full.
Chain INPUT (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         
    1    52 ACCEPT     tcp  --  any    any     anywhere             anywhere             tcp dpt:ssh
    0     0 ACCEPT     all  --  lo     any     anywhere             anywhere            
    0     0 ACCEPT     all  --  any    any     anywhere             anywhere             ctstate RELATED,ESTABLISHED

Chain FORWARD (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT 1 packets, 880 bytes)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 ACCEPT     all  --  any    lo      anywhere             anywhere            
[root@c72ca ~]# 
```

##Components
The solution components are:

1. Dogtag CA, pki-CA.rpm; Certificate Authority
1. Dogtag KRA, pki-KRA; Key Recovery Authority
1. 389, 389-ds-base; Directory Service

Dogtag KRA is not strictly required, but advisable. 389 is a dependency for both Dogtag CA and KRA authorities.

##Name Resolution
DNS in my environment will be FreeIPA, but the Dogtag CA is a dependency to build FreeIPA. As such, configure the host with a static IP address and update `/etc/hosts` to meet the requirement for name resolution of the 389-ds-base directory service. Using host name c72ca.rhlab.net and IP address 192.168.122.21/24 results with:

```
[root@c72ca ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.122.21 c72ca.rhlab.net c72ca
```

##Entropy (optional)
Entropy in virtual machines can be a bit of a challenge. At this time, I am using "haveged" but I am hoping the oVirt project will resolve the issues with a better implementation of their `/dev/random`. Please research and understand the pros/cons of haveged for yourself.

Further reading:

1. http://wiki.qemu.org/Features-Done/VirtIORNG.
1. https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Virtualization_Deployment_and_Administration_Guide/sect-Guest_virtual_machine_device_configuration-Random_number_generator_device.html

###EPEL
```
[root@c72ca ~]# yum install epel-release
```

###haveged

```
[root@c72ca ~]# yum install haveged
```

```
[root@c72ca ~]# systemctl enable haveged
Created symlink from /etc/systemd/system/multi-user.target.wants/haveged.service to /usr/lib/systemd/system/haveged.service.
[root@c72ca ~]# systemctl start haveged
[root@c72ca ~]# systemctl status haveged
● haveged.service - Entropy Daemon based on the HAVEGE algorithm
   Loaded: loaded (/usr/lib/systemd/system/haveged.service; enabled; vendor preset: disabled)
   Active: active (running) since Mon 2016-07-18 16:14:23 PDT; 48s ago
     Docs: man:haveged(8)
           http://www.issihosts.com/haveged/
 Main PID: 2686 (haveged)
   CGroup: /system.slice/haveged.service
           └─2686 /usr/sbin/haveged -w 1024 -v 1 --Foreground

Jul 18 16:14:23 c72ca.rhlab.net systemd[1]: Started Entropy Daemon based ....
Jul 18 16:14:23 c72ca.rhlab.net systemd[1]: Starting Entropy Daemon based....
Jul 18 16:14:24 c72ca.rhlab.net haveged[2686]: haveged: ver: 1.9.1; arch: ...
Jul 18 16:14:24 c72ca.rhlab.net haveged[2686]: haveged: cpu: (L4 VC); data...
Jul 18 16:14:24 c72ca.rhlab.net haveged[2686]: haveged: tot tests(BA8): A:...
Jul 18 16:14:24 c72ca.rhlab.net haveged[2686]: haveged: fills: 0, generate...
Hint: Some lines were ellipsized, use -l to show in full.
[root@c72ca ~]# 
```

##389 & PKI Packages

```
[root@c72ca ~]# yum install 389-ds-base pki-ca pki-kra
```

Results

```
=============================================================================
 Package                     Arch   Version                    Repository
                                                                        Size
=============================================================================
Installing:
 389-ds-base                 x86_64 1.3.4.0-32.el7_2           updates 1.7 M
 pki-ca                      noarch 10.2.5-10.el7_2            updates 458 k
 pki-kra                     noarch 10.2.5-10.el7_2            updates 241 k
Installing for dependencies:
 389-ds-base-libs            x86_64 1.3.4.0-32.el7_2           updates 635 k
 GConf2                      x86_64 3.2.6-8.el7                base    1.0 M
 ant                         noarch 1.9.2-9.el7                base    1.9 M
 antlr-tool                  noarch 2.7.7-30.el7               base    357 k
 apache-commons-cli          noarch 1.2-13.el7                 base     50 k
 apache-commons-codec        noarch 1.8-7.el7                  base    223 k
 apache-commons-collections  noarch 3.2.1-22.el7_2             updates 509 k
 apache-commons-daemon       x86_64 1.0.13-6.el7               base     54 k
 apache-commons-dbcp         noarch 1.4-17.el7                 base    167 k
 apache-commons-io           noarch 1:2.4-12.el7               base    189 k
 apache-commons-lang         noarch 2.6-15.el7                 base    276 k
 apache-commons-logging      noarch 1.1.2-7.el7                base     78 k
 apache-commons-pool         noarch 1.6-9.el7                  base    113 k
 args4j                      noarch 2.0.16-13.el7              base     70 k
 atk                         x86_64 2.14.0-1.el7               base    251 k
 audit-libs-python           x86_64 2.4.1-5.el7                base     69 k
 avalon-framework            noarch 4.3-10.el7                 base     88 k
 avalon-logkit               noarch 2.1-14.el7                 base     87 k
 bcel                        noarch 5.2-18.el7                 base    469 k
 bea-stax                    noarch 1.2.0-9.el7                base    176 k
 bea-stax-api                noarch 1.2.0-9.el7                base     31 k
 cairo                       x86_64 1.14.2-1.el7               base    711 k
 checkpolicy                 x86_64 2.1.12-6.el7               base    247 k
 codemodel                   noarch 2.6-9.el7                  base    164 k
 cups-libs                   x86_64 1:1.6.3-22.el7             base    355 k
 cyrus-sasl-gssapi           x86_64 2.1.26-20.el7_2            updates  40 k
 cyrus-sasl-md5              x86_64 2.1.26-20.el7_2            updates  56 k
 dom4j                       noarch 1.6.1-20.el7               base    277 k
 easymock2                   noarch 2.5.2-12.el7               base     92 k
 ecj                         x86_64 1:4.2.1-8.el7              base    1.4 M
 flac-libs                   x86_64 1.3.0-5.el7_1              base    169 k
 fontconfig                  x86_64 2.10.95-7.el7              base    228 k
 fontpackages-filesystem     noarch 1.44-8.el7                 base    9.9 k
 gdk-pixbuf2                 x86_64 2.31.6-3.el7               base    559 k
 geronimo-jms                noarch 1.1.1-19.el7               base     31 k
 geronimo-jta                noarch 1.1.1-17.el7               base     20 k
 giflib                      x86_64 4.1.6-9.el7                base     40 k
 glassfish-dtd-parser        noarch 1.2-0.8.20120120svn.el7    base     70 k
 glassfish-fastinfoset       noarch 1.2.12-9.el7               base    272 k
 glassfish-jaxb              noarch 2.2.5-6.el7                base    1.8 M
 glassfish-jaxb-api          noarch 2.2.7-4.el7                base     92 k
 graphite2                   x86_64 1.3.6-1.el7_2              updates 112 k
 gsm                         x86_64 1.0.13-11.el7              base     30 k
 gtk2                        x86_64 2.24.28-8.el7              base    3.4 M
 hamcrest                    noarch 1.3-6.el7                  base    124 k
 harfbuzz                    x86_64 0.9.36-1.el7               base    156 k
 hicolor-icon-theme          noarch 0.12-7.el7                 base     42 k
 hsqldb                      noarch 1:1.8.1.3-13.el7           base    950 k
 httpcomponents-client       noarch 4.2.5-5.el7_0              base    425 k
 httpcomponents-core         noarch 4.2.4-6.el7                base    466 k
 isorelax                    noarch 1:0-0.15.release20050331.el7
                                                               base     75 k
 istack-commons              noarch 2.17-4.el7                 base    100 k
 jackson                     noarch 1.9.4-7.el7                base    1.0 M
 jakarta-commons-httpclient  noarch 1:3.1-16.el7_0             base    241 k
 jakarta-oro                 noarch 2.0.8-16.el7               base     78 k
 jasper-libs                 x86_64 1.900.1-29.el7             base    149 k
 java-1.7.0-openjdk          x86_64 1:1.7.0.101-2.6.6.1.el7_2  updates 209 k
 java-1.7.0-openjdk-devel    x86_64 1:1.7.0.101-2.6.6.1.el7_2  updates 9.2 M
 java-1.7.0-openjdk-headless x86_64 1:1.7.0.101-2.6.6.1.el7_2  updates  25 M
 java-1.8.0-openjdk          x86_64 1:1.8.0.91-1.b14.el7_2     updates 219 k
 java-1.8.0-openjdk-headless x86_64 1:1.8.0.91-1.b14.el7_2     updates  31 M
 javamail                    noarch 1.4.6-8.el7                base    758 k
 javapackages-tools          noarch 3.4.1-11.el7               base     73 k
 javassist                   noarch 3.16.1-10.el7              base    627 k
 jaxen                       noarch 1.1.3-11.el7               base    204 k
 jbigkit-libs                x86_64 2.0-11.el7                 base     46 k
 jboss-annotations-1.1-api   noarch 1.0.1-0.6.20120212git76e1a2.el7
                                                               base     20 k
 jdom                        noarch 1.1.3-6.el7                base    174 k
 jing                        noarch 20091111-14.el7            base    611 k
 joda-convert                noarch 1.3-5.el7                  base     46 k
 joda-time                   noarch 2.2-3.tzdata2013c.el7      base    484 k
 jsr-311                     noarch 1.1.1-6.el7                base     45 k
 jss                         x86_64 4.2.6-37.el7               base    696 k
 junit                       noarch 4.11-8.el7                 base    261 k
 jvnet-parent                noarch 4-2.el7                    base     10 k
 ldapjdk                     noarch 4.18-14.el7                base    315 k
 libICE                      x86_64 1.0.9-2.el7                base     65 k
 libSM                       x86_64 1.2.2-2.el7                base     39 k
 libX11                      x86_64 1.6.3-2.el7                base    605 k
 libX11-common               noarch 1.6.3-2.el7                base    162 k
 libXau                      x86_64 1.0.8-2.1.el7              base     29 k
 libXcomposite               x86_64 0.4.4-4.1.el7              base     22 k
 libXcursor                  x86_64 1.1.14-2.1.el7             base     30 k
 libXdamage                  x86_64 1.1.4-4.1.el7              base     20 k
 libXext                     x86_64 1.3.3-3.el7                base     39 k
 libXfixes                   x86_64 5.0.1-2.1.el7              base     18 k
 libXfont                    x86_64 1.5.1-2.el7                base    150 k
 libXft                      x86_64 2.3.2-2.el7                base     58 k
 libXi                       x86_64 1.7.4-2.el7                base     40 k
 libXinerama                 x86_64 1.1.3-2.1.el7              base     14 k
 libXrandr                   x86_64 1.4.2-2.el7                base     26 k
 libXrender                  x86_64 0.9.8-2.1.el7              base     25 k
 libXtst                     x86_64 1.2.2-2.1.el7              base     20 k
 libXxf86vm                  x86_64 1.1.3-2.1.el7              base     17 k
 libasyncns                  x86_64 0.8-7.el7                  base     26 k
 libcgroup                   x86_64 0.41-8.el7                 base     64 k
 libevent                    x86_64 2.0.21-4.el7               base    214 k
 libfontenc                  x86_64 1.1.2-3.el7                base     30 k
 libicu                      x86_64 50.1.2-15.el7              base    6.9 M
 libjpeg-turbo               x86_64 1.2.90-5.el7               base    134 k
 libogg                      x86_64 2:1.3.0-7.el7              base     24 k
 libpng                      x86_64 2:1.5.13-7.el7_2           updates 213 k
 libselinux-python           x86_64 2.2.2-6.el7                base    247 k
 libsemanage-python          x86_64 2.1.10-18.el7              base     94 k
 libsndfile                  x86_64 1.0.25-10.el7              base    149 k
 libtalloc                   x86_64 2.1.5-1.el7_2              updates  34 k
 libtevent                   x86_64 0.9.26-1.el7_2.1           updates  33 k
 libthai                     x86_64 0.1.14-9.el7               base    187 k
 libtiff                     x86_64 4.0.3-14.el7               base    167 k
 libvorbis                   x86_64 1:1.3.3-8.el7              base    204 k
 libxcb                      x86_64 1.11-4.el7                 base    189 k
 libxshmfence                x86_64 1.2-1.el7                  base    7.2 k
 libxslt                     x86_64 1.1.28-5.el7               base    242 k
 lksctp-tools                x86_64 1.0.13-3.el7               base     87 k
 lm_sensors-libs             x86_64 3.3.4-11.el7               base     40 k
 log4j                       noarch 1.2.17-15.el7              base    443 k
 mesa-libEGL                 x86_64 10.6.5-3.20150824.el7      base     74 k
 mesa-libGL                  x86_64 10.6.5-3.20150824.el7      base    184 k
 mesa-libgbm                 x86_64 10.6.5-3.20150824.el7      base     40 k
 mesa-libglapi               x86_64 10.6.5-3.20150824.el7      base     39 k
 msv-msv                     noarch 1:2013.5.1-6.el7           base    3.7 M
 msv-xsdlib                  noarch 1:2013.5.1-6.el7           base    1.1 M
 net-snmp-agent-libs         x86_64 1:5.7.2-24.el7_2.1         updates 702 k
 net-snmp-libs               x86_64 1:5.7.2-24.el7_2.1         updates 747 k
 net-tools                   x86_64 2.0-0.17.20131004git.el7   base    304 k
 nuxwdog                     x86_64 1.0.3-4.el7_2              updates  53 k
 nuxwdog-client-java         x86_64 1.0.3-4.el7_2              updates  11 k
 objectweb-asm               noarch 3.3.1-9.el7                base    197 k
 openldap-clients            x86_64 2.4.40-9.el7_2             updates 186 k
 pango                       x86_64 1.36.8-2.el7               base    287 k
 pcsc-lite-libs              x86_64 1.8.8-6.el7                base     34 k
 perl                        x86_64 4:5.16.3-286.el7           base    8.0 M
 perl-Archive-Tar            noarch 1.92-2.el7                 base     73 k
 perl-Carp                   noarch 1.26-244.el7               base     19 k
 perl-Compress-Raw-Bzip2     x86_64 2.061-3.el7                base     32 k
 perl-Compress-Raw-Zlib      x86_64 1:2.061-4.el7              base     57 k
 perl-DB_File                x86_64 1.830-6.el7                base     74 k
 perl-Data-Dumper            x86_64 2.145-3.el7                base     47 k
 perl-Encode                 x86_64 2.51-7.el7                 base    1.5 M
 perl-Exporter               noarch 5.68-3.el7                 base     28 k
 perl-File-Path              noarch 2.09-2.el7                 base     26 k
 perl-File-Slurp             noarch 9999.19-6.el7              base     42 k
 perl-File-Temp              noarch 0.23.01-3.el7              base     56 k
 perl-Filter                 x86_64 1.49-3.el7                 base     76 k
 perl-Getopt-Long            noarch 2.40-2.el7                 base     56 k
 perl-HTTP-Tiny              noarch 0.033-3.el7                base     38 k
 perl-IO-Compress            noarch 2.061-2.el7                base    260 k
 perl-IO-Zlib                noarch 1:1.10-286.el7             base     50 k
 perl-Mozilla-LDAP           x86_64 1.5.3-12.el7               base    147 k
 perl-NetAddr-IP             x86_64 4.069-3.el7                base    125 k
 perl-Package-Constants      noarch 1:0.02-286.el7             base     44 k
 perl-PathTools              x86_64 3.40-5.el7                 base     82 k
 perl-Pod-Escapes            noarch 1:1.04-286.el7             base     50 k
 perl-Pod-Perldoc            noarch 3.20-4.el7                 base     87 k
 perl-Pod-Simple             noarch 1:3.28-4.el7               base    216 k
 perl-Pod-Usage              noarch 1.63-3.el7                 base     27 k
 perl-Scalar-List-Utils      x86_64 1.27-248.el7               base     36 k
 perl-Socket                 x86_64 2.010-3.el7                base     49 k
 perl-Storable               x86_64 2.45-3.el7                 base     77 k
 perl-Text-ParseWords        noarch 3.29-4.el7                 base     14 k
 perl-Time-HiRes             x86_64 4:1.9725-3.el7             base     45 k
 perl-Time-Local             noarch 1.2300-2.el7               base     24 k
 perl-constant               noarch 1.27-2.el7                 base     19 k
 perl-libs                   x86_64 4:5.16.3-286.el7           base    687 k
 perl-macros                 x86_64 4:5.16.3-286.el7           base     43 k
 perl-parent                 noarch 1:0.225-244.el7            base     12 k
 perl-podlators              noarch 2.5.1-3.el7                base    112 k
 perl-threads                x86_64 1.87-4.el7                 base     49 k
 perl-threads-shared         x86_64 1.43-6.el7                 base     39 k
 pixman                      x86_64 0.32.6-3.el7               base    254 k
 pki-base                    noarch 10.2.5-10.el7_2            updates 1.2 M
 pki-server                  noarch 10.2.5-10.el7_2            updates 2.9 M
 pki-tools                   x86_64 10.2.5-10.el7_2            updates 577 k
 policycoreutils-python      x86_64 2.2.5-20.el7               base    435 k
 psmisc                      x86_64 22.20-9.el7                base    140 k
 pulseaudio-libs             x86_64 6.0-7.el7                  base    576 k
 python-IPy                  noarch 0.75-6.el7                 base     32 k
 python-backports            x86_64 1.0-8.el7                  base    5.8 k
 python-backports-ssl_match_hostname
                             noarch 3.4.0.2-4.el7              base     12 k
 python-chardet              noarch 2.2.1-1.el7_1              base    227 k
 python-javapackages         noarch 3.4.1-11.el7               base     31 k
 python-ldap                 x86_64 2.4.15-2.el7               base    159 k
 python-lxml                 x86_64 3.2.1-4.el7                base    758 k
 python-requests             noarch 2.6.0-1.el7_1              base     94 k
 python-six                  noarch 1.9.0-2.el7                base     29 k
 python-urllib3              noarch 1.10.2-2.el7_1             base    100 k
 qdox                        noarch 1.12.1-9.el7               base    170 k
 regexp                      noarch 1.5-13.el7                 base     47 k
 relaxngDatatype             noarch 1.0-11.el7                 base     15 k
 resteasy-base-atom-provider noarch 3.0.6-1.el7                base     41 k
 resteasy-base-client        noarch 3.0.6-1.el7                base    126 k
 resteasy-base-jackson-provider
                             noarch 3.0.6-1.el7                base     13 k
 resteasy-base-jaxb-provider noarch 3.0.6-1.el7                base     65 k
 resteasy-base-jaxrs         noarch 3.0.6-1.el7                base    731 k
 resteasy-base-jaxrs-api     noarch 3.0.6-1.el7                base     96 k
 rngom                       noarch 201103-0.8.20120119svn.el7 base    266 k
 scannotation                noarch 1.0.3-0.7.r12.el7          base     23 k
 setools-libs                x86_64 3.3.7-46.el7               base    485 k
 stax-ex                     noarch 1.7.1-6.el7                base     33 k
 stax2-api                   noarch 3.1.1-10.el7               base    165 k
 svrcore                     x86_64 4.0.4-11.el7               base     17 k
 tomcat                      noarch 7.0.54-2.el7_1             base     85 k
 tomcat-el-2.2-api           noarch 7.0.54-2.el7_1             base     76 k
 tomcat-jsp-2.2-api          noarch 7.0.54-2.el7_1             base     90 k
 tomcat-lib                  noarch 7.0.54-2.el7_1             base    3.7 M
 tomcat-servlet-3.0-api      noarch 7.0.54-2.el7_1             base    207 k
 tomcatjss                   noarch 7.1.2-1.el7                base     34 k
 ttmkfdir                    x86_64 3.0.9-42.el7               base     48 k
 txw2                        noarch 20110809-8.el7             base    134 k
 tzdata-java                 noarch 2016f-1.el7                updates 179 k
 velocity                    noarch 1.7-10.el7                 base    414 k
 ws-jaxme                    noarch 0.5.2-10.el7               base    1.1 M
 xalan-j2                    noarch 2.7.1-23.el7               base    1.9 M
 xerces-j2                   noarch 2.11.0-17.el7_0            base    1.1 M
 xml-commons-apis            noarch 1.4.01-16.el7              base    227 k
 xml-commons-resolver        noarch 1.2-15.el7                 base    108 k
 xorg-x11-font-utils         x86_64 1:7.5-20.el7               base     87 k
 xorg-x11-fonts-Type1        noarch 7.5-9.el7                  base    521 k
 xpp3                        noarch 1.1.3.8-11.el7             base    336 k
 xsom                        noarch 0-10.20110809svn.el7       base    380 k

Transaction Summary
=============================================================================
Install  3 Packages (+220 Dependent packages)

Total download size: 145 M
Installed size: 416 M
Is this ok [y/d/N]: 
```

***
*Dogtag Server Theme (optional)*

As a Root CA, I would not advise using the Dogtag web CA / KRA portals, but if you want to use them, install the missing themes package. Unfortunately, they do not reside in the CentOS repository. An oversight or some well intentioned person resulted with them being absent, so you the closest Fedora package or roll your own from source.

```
yum install https://archives.fedoraproject.org/pub/fedora/linux/releases/23/Everything/x86_64/os/Packages/d/dogtag-pki-server-theme-10.2.6-1.fc23.noarch.rpm
```

Results

```
=============================================================================
 Package
    Arch   Version       Repository                                     Size
=============================================================================
Installing:
 dogtag-pki-server-theme
    noarch 10.2.6-1.fc23 /dogtag-pki-server-theme-10.2.6-1.fc23.noarch 525 k

Transaction Summary
=============================================================================
Install  1 Package

Total size: 525 k
Installed size: 525 k
Is this ok [y/d/N]: 
```

***

##Setup 389 Directory Service

Begin setup by executing the `setup-ds.pl` to setup 389. See "Results" for details and note the account names and passwords.

```
[root@c72ca ~]# /usr/sbin/setup-ds.pl
```

Results

```
==============================================================================
This program will set up the 389 Directory Server.

It is recommended that you have "root" privilege to set up the software.
Tips for using this  program:
  - Press "Enter" to choose the default and go to the next screen
  - Type "Control-B" or the word "back" then "Enter" to go back to the previous screen
  - Type "Control-C" to cancel the setup program

Would you like to continue with set up? [yes]: 

==============================================================================
Your system has been scanned for potential problems, missing patches,
etc.  The following output is a report of the items found that need to
be addressed before running this software in a production
environment.

389 Directory Server system tuning analysis version 23-FEBRUARY-2012.

NOTICE : System is x86_64-unknown-linux3.10.0-327.22.2.el7.x86_64 (2 processors).

NOTICE : The net.ipv4.tcp_keepalive_time is set to 7200000 milliseconds
(120 minutes).  This may cause temporary server congestion from lost
client connections.

WARNING: There are only 1024 file descriptors (soft limit) available, which
limit the number of simultaneous connections.  

WARNING  : The warning messages above should be reviewed before proceeding.

Would you like to continue? [no]: yes

==============================================================================
Choose a setup type:

   1. Express
       Allows you to quickly set up the servers using the most
       common options and pre-defined defaults. Useful for quick
       evaluation of the products.

   2. Typical
       Allows you to specify common defaults and options.

   3. Custom
       Allows you to specify more advanced options. This is 
       recommended for experienced server administrators only.

To accept the default shown in brackets, press the Enter key.

Choose a setup type [2]: 

==============================================================================
Enter the fully qualified domain name of the computer
on which you're setting up server software. Using the form
<hostname>.<domainname>
Example: eros.example.com.

To accept the default shown in brackets, press the Enter key.

Warning: This step may take a few minutes if your DNS servers
can not be reached or if DNS is not configured correctly.  If
you would rather not wait, hit Ctrl-C and run this program again
with the following command line option to specify the hostname:

    General.FullMachineName=your.hostname.domain.name

Computer name [c72ca.rhlab.net]: 

==============================================================================
The server must run as a specific user in a specific group.
It is strongly recommended that this user should have no privileges
on the computer (i.e. a non-root user).  The setup procedure
will give this user/group some permissions in specific paths/files
to perform server-specific operations.

If you have not yet created a user and group for the server,
create this user and group using your native operating
system utilities.

System User [nobody]: 
System Group [nobody]: 

==============================================================================
The standard directory server network port number is 389.  However, if
you are not logged as the superuser, or port 389 is in use, the
default value will be a random unused port number greater than 1024.
If you want to use port 389, make sure that you are logged in as the
superuser, that port 389 is not in use.

Directory server network port [389]: 

==============================================================================
Each instance of a directory server requires a unique identifier.
This identifier is used to name the various
instance specific files and directories in the file system,
as well as for other uses as a server instance identifier.

Directory server identifier [c72ca]: 

==============================================================================
The suffix is the root of your directory tree.  The suffix must be a valid DN.
It is recommended that you use the dc=domaincomponent suffix convention.
For example, if your domain is example.com,
you should use dc=example,dc=com for your suffix.
Setup will create this initial suffix for you,
but you may have more than one suffix.
Use the directory server utilities to create additional suffixes.

Suffix [dc=rhlab, dc=net]: 

==============================================================================
Certain directory server operations require an administrative user.
This user is referred to as the Directory Manager and typically has a
bind Distinguished Name (DN) of cn=Directory Manager.
You will also be prompted for the password for this user.  The password must
be at least 8 characters long, and contain no spaces.
Press Control-B or type the word "back", then Enter to back up and start over.

Directory Manager DN [cn=Directory Manager]: 
Password: 
Password (confirm): 
Your new DS instance 'c72ca' was successfully created.
Exiting . . .
Log file is '/tmp/setupGePFCt.log'

[root@c72ca ~]# 
```


##Setup Dogtag CA
Dogtag uses `pkispawn` for component setup where `-s` to specify the component to configure.

```
[root@c72ca ~]# pkispawn -s CA
```

results

```
IMPORTANT:

    Interactive installation currently only exists for very basic deployments!

    For example, deployments intent upon using advanced features such as:

        * Cloning,
        * Elliptic Curve Cryptography (ECC),
        * External CA,
        * Hardware Security Module (HSM),
        * Subordinate CA,
        * etc.,

    must provide the necessary override parameters in a separate
    configuration file.

    Run 'man pkispawn' for details.

Tomcat:
  Instance [pki-tomcat]: 
  HTTP port [8080]: 
  Secure HTTP port [8443]: 
  AJP port [8009]: 
  Management port [8005]: 

Administrator:
  Username [caadmin]: 
  Password: 
  Verify password: 
  Import certificate (Yes/No) [N]? 
  Export certificate to [/root/.dogtag/pki-tomcat/ca_admin.cert]: 
Directory Server:
  Hostname [c72ca.rhlab.net]: 
  Use a secure LDAPS connection (Yes/No/Quit) [N]? 
  LDAP Port [389]: 
  Bind DN [cn=Directory Manager]: 
  Password: 
  Base DN [o=pki-tomcat-CA]: 

Security Domain:
  Name [rhlab.net Security Domain]: 

Begin installation (Yes/No/Quit)? Yes

Log file: /var/log/pki/pki-ca-spawn.20160718160724.log
Installing CA into /var/lib/pki/pki-tomcat.
Storing deployment configuration into /etc/sysconfig/pki/tomcat/pki-tomcat/ca/deployment.cfg.
/usr/lib/python2.7/site-packages/urllib3/connectionpool.py:769: InsecureRequestWarning: Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.org/en/latest/security.html
  InsecureRequestWarning)
Notice: Trust flag u is set automatically if the private key is present.
Created symlink from /etc/systemd/system/multi-user.target.wants/pki-tomcatd.target to /usr/lib/systemd/system/pki-tomcatd.target.

    ==========================================================================
                                INSTALLATION SUMMARY
    ==========================================================================

      Administrator's username:             caadmin
      Administrator's PKCS #12 file:
            /root/.dogtag/pki-tomcat/ca_admin_cert.p12

      To check the status of the subsystem:
            systemctl status pki-tomcatd@pki-tomcat.service

      To restart the subsystem:
            systemctl restart pki-tomcatd@pki-tomcat.service

      The URL for the subsystem is:
            https://c72ca.rhlab.net:8443/ca

      PKI instances will be enabled upon system boot

    ==========================================================================

[root@c72ca ~]# 
```

***
*Note:*

The insecure request warning "Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See https://urllib3.readthedocs.org/en/latest/security.html

Need to research.

***

##Setup Dogtag KRA
Next, we setup the KRA using pkispawn.

```
[root@c72ca ~]# pkispawn -s KRA
```

```
IMPORTANT:

    Interactive installation currently only exists for very basic deployments!

    For example, deployments intent upon using advanced features such as:

        * Cloning,
        * Elliptic Curve Cryptography (ECC),
        * External CA,
        * Hardware Security Module (HSM),
        * Subordinate CA,
        * etc.,

    must provide the necessary override parameters in a separate
    configuration file.

    Run 'man pkispawn' for details.

Tomcat:
  Instance [pki-tomcat]: 

Administrator:
  Username [kraadmin]: 
  Password: 
  Verify password: 
  Import certificate (Yes/No) [Y]? 
  Import certificate from [/root/.dogtag/pki-tomcat/ca_admin.cert]: 
  Export certificate to [/root/.dogtag/pki-tomcat/kra_admin.cert]: 
Directory Server:
  Hostname [c72ca.rhlab.net]: 
  Use a secure LDAPS connection (Yes/No/Quit) [N]? 
  LDAP Port [389]: 
  Bind DN [cn=Directory Manager]: 
  Password: 
  Base DN [o=pki-tomcat-KRA]: 

Security Domain:
  Hostname [c72ca.rhlab.net]: 
  Secure HTTP port [8443]: 
/usr/lib/python2.7/site-packages/urllib3/connectionpool.py:769: InsecureRequestWarning: Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.org/en/latest/security.html
  InsecureRequestWarning)
  Name: rhlab.net Security Domain
  Username [caadmin]: 
  Password: 

Begin installation (Yes/No/Quit)? Yes

Log file: /var/log/pki/pki-kra-spawn.20160718161007.log
Installing KRA into /var/lib/pki/pki-tomcat.
Storing deployment configuration into /etc/sysconfig/pki/tomcat/pki-tomcat/kra/deployment.cfg.

    ==========================================================================
                                INSTALLATION SUMMARY
    ==========================================================================

      Administrator's username:             kraadmin

      To check the status of the subsystem:
            systemctl status pki-tomcatd@pki-tomcat.service

      To restart the subsystem:
            systemctl restart pki-tomcatd@pki-tomcat.service

      The URL for the subsystem is:
            https://c72ca.rhlab.net:8443/kra

      PKI instances will be enabled upon system boot

    ==========================================================================

[root@c72ca ~]# 
```

***
*Note*

Again, we see an insecure request warning as with the CA setup.

***

##to be continued..


##Next
Next article in the series is X. 
