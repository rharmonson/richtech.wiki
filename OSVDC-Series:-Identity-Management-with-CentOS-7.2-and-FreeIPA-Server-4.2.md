#[DRAFT]Identity Management with CentOS 7.2 and FreeIPA Server 4.2
Published: DRAFT

Article X of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

Prior to beginning the installation of FreeIPA, complete a minimal CentOS 7 installation. You may use my guide found at:

[https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide](https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide)

##FreeIPA Master

###Name Resolution

*Caution!*

Your `/etc/sysconfig/network-scripts/ifcfg-*` file(s) may have `DNS1` and `DNS2` entries which NetworkManager may inject into the `resolv.conf` which breaks DNS resolutoin for FreeIPA. Remove `DNS1` and `DNS2` entries in `ifcfg` files, update `resolv.conf` if necessary before installing FreeIPA. During installation of FreeIPA, FreeIPA will appropriately update `resolv.conf` to resolve against itself. 

###Firewall Requirements
Assumption is that NetworkManager has been removed and package `iptables-services` is installed if you followed my CentOS 7 1511 Minimal Base Guide. Otherwise

FreeIPA has the following firewall requirements for incoming connections:
```
	TCP Ports:
	  * 80, 443: HTTP/HTTPS
	  * 389, 636: LDAP/LDAPS
	  * 88, 464: kerberos
	  * 53: bind
	  * 8080, 8443: PKI
	UDP Ports:
	  * 88, 464: kerberos
	  * 53: bind
	  * 123: ntp
```
Create shell script `freeipa.fw` as shown below and `# /bin/bash < freeipa.fw` or execute each of the iptables lines or `chmod +x` the script file to execute `./freeipa.fw`.

```
#!/bin/bash
#Clear or flush existing rules
iptables -F

#Reinstate Default Policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT

#Permit returning connections (stateful)
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

#Permit SSH
iptables -I INPUT -p tcp --dport 22 -j ACCEPT

#Permit ICMP Echo
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

#FreeIPA Server & DNS Requirements
iptables -I INPUT -p udp --dport 53 -j ACCEPT
iptables -I INPUT -p tcp --dport 53 -j ACCEPT
iptables -I INPUT -p tcp --dport 80 -j ACCEPT
iptables -I INPUT -p udp --dport 88 -j ACCEPT
iptables -I INPUT -p tcp --dport 88 -j ACCEPT
iptables -I INPUT -p udp --dport 123 -j ACCEPT
iptables -I INPUT -p tcp --dport 389 -j ACCEPT
iptables -I INPUT -p tcp --dport 443 -j ACCEPT
iptables -I INPUT -p udp --dport 464 -j ACCEPT
iptables -I INPUT -p tcp --dport 464 -j ACCEPT
iptables -I INPUT -p tcp --dport 636 -j ACCEPT
iptables -I INPUT -p tcp --dport 8080 -j ACCEPT
iptables -I INPUT -p tcp --dport 8443 -j ACCEPT

#Save & Restart iptables
#You may want to comment the lines below and inspect the changes
#using iptables -L -v prior to save
service iptables save
systemctl restart iptables
```

Check your work using `iptables -L -v`

If satisfied, execute the following:

```
# service iptables save
iptables: Saving firewall rules to /etc/sysconfig/iptables:[  OK  ]
# systemctl restart iptables
```

###Authconfig (optional)
During the creation of an IPA Replica, `ipa-replica-install` is used with `--mkhomedir` argument, however, an alternative is to enable the auto-creation of home directories using `authconfig`. I have seen several cries for help with the resolution ` use authconfig` to remedy the installation errors. I felt it needed to called out. I use `--mkhomedir` not `authconfig`.

Execute the following:
```
# authconfig --update --enablemkhomedir
```

###Entropy (optional)

I experienced errors with "entropy" until installing the EPEL repository and its haveged package. This is optional and may have little to no benefit. Further research is needed.

```
# yum install epel-release
# yum install haveged

================================================================================
 Package           Arch             Version                Repository      Size
================================================================================
Installing:
 haveged           x86_64           1.9.1-1.el7            epel            61 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 61 k
Installed size: 181 k
Is this ok [y/d/N]:
```

Next, enable and start haveged

```
# systemctl enable haveged
Created symlink from /etc/systemd/system/multi-user.target.wants/haveged.service to /usr/lib/systemd/system/haveged.service.
# systemctl start haveged
```

###Install IDM Group

To install FreeIPA and related idenity packages

```
# yum groupinstall "Identity Management Server" 
```

Results

```
======================================================================================
 Package                         Arch   Version                         Repository
                                                                                 Size
======================================================================================
Installing for group install "Identity Management Server":
 389-ds-base                     x86_64 1.3.4.0-30.el7_2                updates 1.7 M
 ipa-admintools                  x86_64 4.2.0-15.0.1.el7.centos.6.1     updates  91 k
 ipa-server                      x86_64 4.2.0-15.0.1.el7.centos.6.1     updates 1.3 M
 pki-ca                          noarch 10.2.5-10.el7_2                 updates 458 k
Installing for dependencies:
 389-ds-base-libs                x86_64 1.3.4.0-30.el7_2                updates 633 k
 GConf2                          x86_64 3.2.6-8.el7                     base    1.0 M
 ant                             noarch 1.9.2-9.el7                     base    1.9 M
 antlr-tool                      noarch 2.7.7-30.el7                    base    357 k
 apache-commons-cli              noarch 1.2-13.el7                      base     50 k
 apache-commons-codec            noarch 1.8-7.el7                       base    223 k
 apache-commons-collections      noarch 3.2.1-22.el7_2                  updates 509 k
 apache-commons-daemon           x86_64 1.0.13-6.el7                    base     54 k
 apache-commons-dbcp             noarch 1.4-17.el7                      base    167 k
 apache-commons-io               noarch 1:2.4-12.el7                    base    189 k
 apache-commons-lang             noarch 2.6-15.el7                      base    276 k
 apache-commons-logging          noarch 1.1.2-7.el7                     base     78 k
 apache-commons-pool             noarch 1.6-9.el7                       base    113 k
 apr                             x86_64 1.4.8-3.el7                     base    103 k
 apr-util                        x86_64 1.5.2-6.el7                     base     92 k
 args4j                          noarch 2.0.16-13.el7                   base     70 k
 atk                             x86_64 2.14.0-1.el7                    base    251 k
 audit-libs-python               x86_64 2.4.1-5.el7                     base     69 k
 autofs                          x86_64 1:5.0.7-54.el7                  base    794 k
 autogen-libopts                 x86_64 5.18-5.el7                      base     66 k
 avalon-framework                noarch 4.3-10.el7                      base     88 k
 avalon-logkit                   noarch 2.1-14.el7                      base     87 k
 bcel                            noarch 5.2-18.el7                      base    469 k
 bea-stax                        noarch 1.2.0-9.el7                     base    176 k
 bea-stax-api                    noarch 1.2.0-9.el7                     base     31 k
 bind-libs                       x86_64 32:9.9.4-29.el7_2.3             updates 1.0 M
 bind-utils                      x86_64 32:9.9.4-29.el7_2.3             updates 200 k
 c-ares                          x86_64 1.10.0-3.el7                    base     78 k
 cairo                           x86_64 1.14.2-1.el7                    base    711 k
 certmonger                      x86_64 0.78.4-1.el7                    base    598 k
 checkpolicy                     x86_64 2.1.12-6.el7                    base    247 k
 codemodel                       noarch 2.6-9.el7                       base    164 k
 cups-libs                       x86_64 1:1.6.3-22.el7                  base    355 k
 cyrus-sasl-gssapi               x86_64 2.1.26-20.el7_2                 updates  40 k
 cyrus-sasl-md5                  x86_64 2.1.26-20.el7_2                 updates  56 k
 dom4j                           noarch 1.6.1-20.el7                    base    277 k
 easymock2                       noarch 2.5.2-12.el7                    base     92 k
 ecj                             x86_64 1:4.2.1-8.el7                   base    1.4 M
 flac-libs                       x86_64 1.3.0-5.el7_1                   base    169 k
 fontawesome-fonts               noarch 4.1.0-1.el7                     base    137 k
 fontconfig                      x86_64 2.10.95-7.el7                   base    228 k
 fontpackages-filesystem         noarch 1.44-8.el7                      base    9.9 k
 gdk-pixbuf2                     x86_64 2.31.6-3.el7                    base    559 k
 geronimo-jms                    noarch 1.1.1-19.el7                    base     31 k
 geronimo-jta                    noarch 1.1.1-17.el7                    base     20 k
 giflib                          x86_64 4.1.6-9.el7                     base     40 k
 glassfish-dtd-parser            noarch 1.2-0.8.20120120svn.el7         base     70 k
 glassfish-fastinfoset           noarch 1.2.12-9.el7                    base    272 k
 glassfish-jaxb                  noarch 2.2.5-6.el7                     base    1.8 M
 glassfish-jaxb-api              noarch 2.2.7-4.el7                     base     92 k
 graphite2                       x86_64 1.3.6-1.el7_2                   updates 112 k
 gsm                             x86_64 1.0.13-11.el7                   base     30 k
 gssproxy                        x86_64 0.4.1-7.el7                     base     84 k
 gtk2                            x86_64 2.24.28-8.el7                   base    3.4 M
 hamcrest                        noarch 1.3-6.el7                       base    124 k
 harfbuzz                        x86_64 0.9.36-1.el7                    base    156 k
 hesiod                          x86_64 3.2.1-3.el7                     base     30 k
 hicolor-icon-theme              noarch 0.12-7.el7                      base     42 k
 hsqldb                          noarch 1:1.8.1.3-13.el7                base    950 k
 httpcomponents-client           noarch 4.2.5-5.el7_0                   base    425 k
 httpcomponents-core             noarch 4.2.4-6.el7                     base    466 k
 httpd                           x86_64 2.4.6-40.el7.centos.1           updates 2.7 M
 httpd-tools                     x86_64 2.4.6-40.el7.centos.1           updates  82 k
 ipa-client                      x86_64 4.2.0-15.0.1.el7.centos.6.1     updates 226 k
 ipa-python                      x86_64 4.2.0-15.0.1.el7.centos.6.1     updates 1.4 M
 isorelax                        noarch 1:0-0.15.release20050331.el7    base     75 k
 istack-commons                  noarch 2.17-4.el7                      base    100 k
 jackson                         noarch 1.9.4-7.el7                     base    1.0 M
 jakarta-commons-httpclient      noarch 1:3.1-16.el7_0                  base    241 k
 jakarta-oro                     noarch 2.0.8-16.el7                    base     78 k
 jasper-libs                     x86_64 1.900.1-29.el7                  base    149 k
 java-1.7.0-openjdk              x86_64 1:1.7.0.101-2.6.6.1.el7_2       updates 209 k
 java-1.7.0-openjdk-devel        x86_64 1:1.7.0.101-2.6.6.1.el7_2       updates 9.2 M
 java-1.7.0-openjdk-headless     x86_64 1:1.7.0.101-2.6.6.1.el7_2       updates  25 M
 java-1.8.0-openjdk              x86_64 1:1.8.0.91-0.b14.el7_2          updates 219 k
 java-1.8.0-openjdk-headless     x86_64 1:1.8.0.91-0.b14.el7_2          updates  31 M
 javamail                        noarch 1.4.6-8.el7                     base    758 k
 javapackages-tools              noarch 3.4.1-11.el7                    base     73 k
 javassist                       noarch 3.16.1-10.el7                   base    627 k
 jaxen                           noarch 1.1.3-11.el7                    base    204 k
 jbigkit-libs                    x86_64 2.0-11.el7                      base     46 k
 jboss-annotations-1.1-api       noarch 1.0.1-0.6.20120212git76e1a2.el7 base     20 k
 jdom                            noarch 1.1.3-6.el7                     base    174 k
 jing                            noarch 20091111-14.el7                 base    611 k
 joda-convert                    noarch 1.3-5.el7                       base     46 k
 joda-time                       noarch 2.2-3.tzdata2013c.el7           base    484 k
 jsr-311                         noarch 1.1.1-6.el7                     base     45 k
 jss                             x86_64 4.2.6-37.el7                    base    696 k
 junit                           noarch 4.11-8.el7                      base    261 k
 jvnet-parent                    noarch 4-2.el7                         base     10 k
 keyutils                        x86_64 1.5.8-3.el7                     base     54 k
 krb5-pkinit                     x86_64 1.13.2-12.el7_2                 updates 154 k
 krb5-server                     x86_64 1.13.2-12.el7_2                 updates 921 k
 krb5-workstation                x86_64 1.13.2-12.el7_2                 updates 765 k
 ldapjdk                         noarch 4.18-14.el7                     base    315 k
 libICE                          x86_64 1.0.9-2.el7                     base     65 k
 libSM                           x86_64 1.2.2-2.el7                     base     39 k
 libX11                          x86_64 1.6.3-2.el7                     base    605 k
 libX11-common                   noarch 1.6.3-2.el7                     base    162 k
 libXau                          x86_64 1.0.8-2.1.el7                   base     29 k
 libXcomposite                   x86_64 0.4.4-4.1.el7                   base     22 k
 libXcursor                      x86_64 1.1.14-2.1.el7                  base     30 k
 libXdamage                      x86_64 1.1.4-4.1.el7                   base     20 k
 libXext                         x86_64 1.3.3-3.el7                     base     39 k
 libXfixes                       x86_64 5.0.1-2.1.el7                   base     18 k
 libXfont                        x86_64 1.5.1-2.el7                     base    150 k
 libXft                          x86_64 2.3.2-2.el7                     base     58 k
 libXi                           x86_64 1.7.4-2.el7                     base     40 k
 libXinerama                     x86_64 1.1.3-2.1.el7                   base     14 k
 libXrandr                       x86_64 1.4.2-2.el7                     base     26 k
 libXrender                      x86_64 0.9.8-2.1.el7                   base     25 k
 libXtst                         x86_64 1.2.2-2.1.el7                   base     20 k
 libXxf86vm                      x86_64 1.1.3-2.1.el7                   base     17 k
 libasyncns                      x86_64 0.8-7.el7                       base     26 k
 libbasicobjects                 x86_64 0.1.1-25.el7                    base     24 k
 libcgroup                       x86_64 0.41-8.el7                      base     64 k
 libcollection                   x86_64 0.6.2-25.el7                    base     40 k
 libdhash                        x86_64 0.4.3-25.el7                    base     27 k
 libevent                        x86_64 2.0.21-4.el7                    base    214 k
 libfontenc                      x86_64 1.1.2-3.el7                     base     30 k
 libicu                          x86_64 50.1.2-15.el7                   base    6.9 M
 libini_config                   x86_64 1.2.0-25.el7                    base     59 k
 libipa_hbac                     x86_64 1.13.0-40.el7_2.4               updates  98 k
 libjpeg-turbo                   x86_64 1.2.90-5.el7                    base    134 k
 libldb                          x86_64 1.1.25-1.el7_2                  updates 125 k
 libnfsidmap                     x86_64 0.25-12.el7                     base     46 k
 libogg                          x86_64 2:1.3.0-7.el7                   base     24 k
 libpath_utils                   x86_64 0.2.1-25.el7                    base     27 k
 libpng                          x86_64 2:1.5.13-7.el7_2                updates 213 k
 libref_array                    x86_64 0.1.5-25.el7                    base     26 k
 libselinux-python               x86_64 2.2.2-6.el7                     base    247 k
 libsemanage-python              x86_64 2.1.10-18.el7                   base     94 k
 libsmbclient                    x86_64 4.2.10-6.el7_2                  updates 119 k
 libsndfile                      x86_64 1.0.25-10.el7                   base    149 k
 libsss_idmap                    x86_64 1.13.0-40.el7_2.4               updates 102 k
 libsss_nss_idmap                x86_64 1.13.0-40.el7_2.4               updates 102 k
 libtalloc                       x86_64 2.1.5-1.el7_2                   updates  34 k
 libtdb                          x86_64 1.3.8-1.el7_2                   updates  45 k
 libtevent                       x86_64 0.9.26-1.el7_2.1                updates  33 k
 libthai                         x86_64 0.1.14-9.el7                    base    187 k
 libtiff                         x86_64 4.0.3-14.el7                    base    167 k
 libtirpc                        x86_64 0.2.4-0.6.el7                   base     85 k
 libverto-tevent                 x86_64 0.2.5-4.el7                     base    9.0 k
 libvorbis                       x86_64 1:1.3.3-8.el7                   base    204 k
 libwbclient                     x86_64 4.2.10-6.el7_2                  updates  96 k
 libxcb                          x86_64 1.11-4.el7                      base    189 k
 libxshmfence                    x86_64 1.2-1.el7                       base    7.2 k
 libxslt                         x86_64 1.1.28-5.el7                    base    242 k
 lksctp-tools                    x86_64 1.0.13-3.el7                    base     87 k
 lm_sensors-libs                 x86_64 3.3.4-11.el7                    base     40 k
 log4j                           noarch 1.2.17-15.el7                   base    443 k
 mailcap                         noarch 2.1.41-2.el7                    base     31 k
 memcached                       x86_64 1.4.15-9.el7                    base     84 k
 mesa-libEGL                     x86_64 10.6.5-3.20150824.el7           base     74 k
 mesa-libGL                      x86_64 10.6.5-3.20150824.el7           base    184 k
 mesa-libgbm                     x86_64 10.6.5-3.20150824.el7           base     40 k
 mesa-libglapi                   x86_64 10.6.5-3.20150824.el7           base     39 k
 mod_auth_gssapi                 x86_64 1.3.1-1.el7                     base     57 k
 mod_nss                         x86_64 1.0.11-6.el7                    base    101 k
 mod_wsgi                        x86_64 3.4-12.el7_0                    base     76 k
 msv-msv                         noarch 1:2013.5.1-6.el7                base    3.7 M
 msv-xsdlib                      noarch 1:2013.5.1-6.el7                base    1.1 M
 net-snmp-agent-libs             x86_64 1:5.7.2-24.el7_2.1              updates 702 k
 net-snmp-libs                   x86_64 1:5.7.2-24.el7_2.1              updates 747 k
 net-tools                       x86_64 2.0-0.17.20131004git.el7        base    304 k
 nfs-utils                       x86_64 1:1.3.0-0.21.el7_2              updates 371 k
 ntp                             x86_64 4.2.6p5-22.el7.centos.2         updates 544 k
 ntpdate                         x86_64 4.2.6p5-22.el7.centos.2         updates  84 k
 nuxwdog                         x86_64 1.0.3-4.el7_2                   updates  53 k
 nuxwdog-client-java             x86_64 1.0.3-4.el7_2                   updates  11 k
 objectweb-asm                   noarch 3.3.1-9.el7                     base    197 k
 oddjob                          x86_64 0.31.5-4.el7                    base     69 k
 oddjob-mkhomedir                x86_64 0.31.5-4.el7                    base     38 k
 open-sans-fonts                 noarch 1.10-1.el7                      base    475 k
 openldap-clients                x86_64 2.4.40-9.el7_2                  updates 186 k
 pam_krb5                        x86_64 2.4.8-4.el7                     base    158 k
 pango                           x86_64 1.36.8-2.el7                    base    287 k
 pcsc-lite-libs                  x86_64 1.8.8-6.el7                     base     34 k
 perl                            x86_64 4:5.16.3-286.el7                base    8.0 M
 perl-Archive-Tar                noarch 1.92-2.el7                      base     73 k
 perl-Carp                       noarch 1.26-244.el7                    base     19 k
 perl-Compress-Raw-Bzip2         x86_64 2.061-3.el7                     base     32 k
 perl-Compress-Raw-Zlib          x86_64 1:2.061-4.el7                   base     57 k
 perl-DB_File                    x86_64 1.830-6.el7                     base     74 k
 perl-Data-Dumper                x86_64 2.145-3.el7                     base     47 k
 perl-Encode                     x86_64 2.51-7.el7                      base    1.5 M
 perl-Exporter                   noarch 5.68-3.el7                      base     28 k
 perl-File-Path                  noarch 2.09-2.el7                      base     26 k
 perl-File-Slurp                 noarch 9999.19-6.el7                   base     42 k
 perl-File-Temp                  noarch 0.23.01-3.el7                   base     56 k
 perl-Filter                     x86_64 1.49-3.el7                      base     76 k
 perl-Getopt-Long                noarch 2.40-2.el7                      base     56 k
 perl-HTTP-Tiny                  noarch 0.033-3.el7                     base     38 k
 perl-IO-Compress                noarch 2.061-2.el7                     base    260 k
 perl-IO-Zlib                    noarch 1:1.10-286.el7                  base     50 k
 perl-Mozilla-LDAP               x86_64 1.5.3-12.el7                    base    147 k
 perl-NetAddr-IP                 x86_64 4.069-3.el7                     base    125 k
 perl-Package-Constants          noarch 1:0.02-286.el7                  base     44 k
 perl-PathTools                  x86_64 3.40-5.el7                      base     82 k
 perl-Pod-Escapes                noarch 1:1.04-286.el7                  base     50 k
 perl-Pod-Perldoc                noarch 3.20-4.el7                      base     87 k
 perl-Pod-Simple                 noarch 1:3.28-4.el7                    base    216 k
 perl-Pod-Usage                  noarch 1.63-3.el7                      base     27 k
 perl-Scalar-List-Utils          x86_64 1.27-248.el7                    base     36 k
 perl-Socket                     x86_64 2.010-3.el7                     base     49 k
 perl-Storable                   x86_64 2.45-3.el7                      base     77 k
 perl-Text-ParseWords            noarch 3.29-4.el7                      base     14 k
 perl-Time-HiRes                 x86_64 4:1.9725-3.el7                  base     45 k
 perl-Time-Local                 noarch 1.2300-2.el7                    base     24 k
 perl-constant                   noarch 1.27-2.el7                      base     19 k
 perl-libs                       x86_64 4:5.16.3-286.el7                base    687 k
 perl-macros                     x86_64 4:5.16.3-286.el7                base     43 k
 perl-parent                     noarch 1:0.225-244.el7                 base     12 k
 perl-podlators                  noarch 2.5.1-3.el7                     base    112 k
 perl-threads                    x86_64 1.87-4.el7                      base     49 k
 perl-threads-shared             x86_64 1.43-6.el7                      base     39 k
 pixman                          x86_64 0.32.6-3.el7                    base    254 k
 pki-base                        noarch 10.2.5-10.el7_2                 updates 1.2 M
 pki-kra                         noarch 10.2.5-10.el7_2                 updates 241 k
 pki-server                      noarch 10.2.5-10.el7_2                 updates 2.9 M
 pki-tools                       x86_64 10.2.5-10.el7_2                 updates 577 k
 policycoreutils-python          x86_64 2.2.5-20.el7                    base    435 k
 psmisc                          x86_64 22.20-9.el7                     base    140 k
 pulseaudio-libs                 x86_64 6.0-7.el7                       base    576 k
 pyOpenSSL                       x86_64 0.13.1-3.el7                    base    133 k
 pytalloc                        x86_64 2.1.5-1.el7_2                   updates  14 k
 python-IPy                      noarch 0.75-6.el7                      base     32 k
 python-backports                x86_64 1.0-8.el7                       base    5.8 k
 python-backports-ssl_match_hostname
                                 noarch 3.4.0.2-4.el7                   base     12 k
 python-cffi                     x86_64 0.8.6-2.el7                     base    131 k
 python-chardet                  noarch 2.2.1-1.el7_1                   base    227 k
 python-cryptography             x86_64 0.8.2-1.el7                     base    435 k
 python-dateutil                 noarch 1.5-7.el7                       base     85 k
 python-dns                      noarch 1.12.0-1.20150617git465785f.el7 base    233 k
 python-enum34                   noarch 1.0.4-1.el7                     base     52 k
 python-javapackages             noarch 3.4.1-11.el7                    base     31 k
 python-kdcproxy                 noarch 0.3.2-1.el7                     base     27 k
 python-kerberos                 x86_64 1.1-15.el7                      base     25 k
 python-krbV                     x86_64 1.0.90-8.el7                    base     54 k
 python-ldap                     x86_64 2.4.15-2.el7                    base    159 k
 python-libipa_hbac              x86_64 1.13.0-40.el7_2.4               updates  93 k
 python-lxml                     x86_64 3.2.1-4.el7                     base    758 k
 python-memcached                noarch 1.48-4.el7                      base     33 k
 python-netaddr                  noarch 0.7.5-7.el7                     base    983 k
 python-nss                      x86_64 0.16.0-3.el7                    base    266 k
 python-ply                      noarch 3.4-10.el7                      base    123 k
 python-pyasn1                   noarch 0.1.6-2.el7                     base     91 k
 python-pycparser                noarch 2.14-1.el7                      base    104 k
 python-qrcode-core              noarch 5.0.1-1.el7                     base     40 k
 python-requests                 noarch 2.6.0-1.el7_1                   base     94 k
 python-setuptools               noarch 0.9.8-4.el7                     base    396 k
 python-six                      noarch 1.9.0-2.el7                     base     29 k
 python-sss-murmur               x86_64 1.13.0-40.el7_2.4               updates  83 k
 python-sssdconfig               noarch 1.13.0-40.el7_2.4               updates 124 k
 python-urllib3                  noarch 1.10.2-2.el7_1                  base    100 k
 python-yubico                   noarch 1.2.3-1.el7                     base     47 k
 pyusb                           noarch 1.0.0-0.11.b1.el7               base     66 k
 qdox                            noarch 1.12.1-9.el7                    base    170 k
 quota                           x86_64 1:4.01-11.el7_2.1               updates 178 k
 quota-nls                       noarch 1:4.01-11.el7_2.1               updates  90 k
 regexp                          noarch 1.5-13.el7                      base     47 k
 relaxngDatatype                 noarch 1.0-11.el7                      base     15 k
 resteasy-base-atom-provider     noarch 3.0.6-1.el7                     base     41 k
 resteasy-base-client            noarch 3.0.6-1.el7                     base    126 k
 resteasy-base-jackson-provider  noarch 3.0.6-1.el7                     base     13 k
 resteasy-base-jaxb-provider     noarch 3.0.6-1.el7                     base     65 k
 resteasy-base-jaxrs             noarch 3.0.6-1.el7                     base    731 k
 resteasy-base-jaxrs-api         noarch 3.0.6-1.el7                     base     96 k
 rngom                           noarch 201103-0.8.20120119svn.el7      base    266 k
 rpcbind                         x86_64 0.2.0-33.el7_2                  updates  57 k
 samba-client-libs               x86_64 4.2.10-6.el7_2                  updates 4.3 M
 samba-common                    noarch 4.2.10-6.el7_2                  updates 272 k
 samba-common-libs               x86_64 4.2.10-6.el7_2                  updates 156 k
 samba-common-tools              x86_64 4.2.10-6.el7_2                  updates 444 k
 samba-libs                      x86_64 4.2.10-6.el7_2                  updates 260 k
 scannotation                    noarch 1.0.3-0.7.r12.el7               base     23 k
 setools-libs                    x86_64 3.3.7-46.el7                    base    485 k
 slapi-nis                       x86_64 0.54-9.el7_2                    updates 140 k
 softhsm                         x86_64 2.0.0rc1-3.el7                  base    282 k
 sssd                            x86_64 1.13.0-40.el7_2.4               updates  91 k
 sssd-ad                         x86_64 1.13.0-40.el7_2.4               updates 216 k
 sssd-client                     x86_64 1.13.0-40.el7_2.4               updates 157 k
 sssd-common                     x86_64 1.13.0-40.el7_2.4               updates 1.1 M
 sssd-common-pac                 x86_64 1.13.0-40.el7_2.4               updates 135 k
 sssd-ipa                        x86_64 1.13.0-40.el7_2.4               updates 254 k
 sssd-krb5                       x86_64 1.13.0-40.el7_2.4               updates 129 k
 sssd-krb5-common                x86_64 1.13.0-40.el7_2.4               updates 155 k
 sssd-ldap                       x86_64 1.13.0-40.el7_2.4               updates 194 k
 sssd-proxy                      x86_64 1.13.0-40.el7_2.4               updates 123 k
 stax-ex                         noarch 1.7.1-6.el7                     base     33 k
 stax2-api                       noarch 3.1.1-10.el7                    base    165 k
 svrcore                         x86_64 4.0.4-11.el7                    base     17 k
 systemd-python                  x86_64 219-19.el7_2.9                  updates  99 k
 tcp_wrappers                    x86_64 7.6-77.el7                      base     78 k
 tomcat                          noarch 7.0.54-2.el7_1                  base     85 k
 tomcat-el-2.2-api               noarch 7.0.54-2.el7_1                  base     76 k
 tomcat-jsp-2.2-api              noarch 7.0.54-2.el7_1                  base     90 k
 tomcat-lib                      noarch 7.0.54-2.el7_1                  base    3.7 M
 tomcat-servlet-3.0-api          noarch 7.0.54-2.el7_1                  base    207 k
 tomcatjss                       noarch 7.1.2-1.el7                     base     34 k
 ttmkfdir                        x86_64 3.0.9-42.el7                    base     48 k
 txw2                            noarch 20110809-8.el7                  base    134 k
 tzdata-java                     noarch 2016d-1.el7                     updates 179 k
 velocity                        noarch 1.7-10.el7                      base    414 k
 wget                            x86_64 1.14-10.el7_0.1                 base    545 k
 words                           noarch 3.0-22.el7                      base    1.4 M
 ws-jaxme                        noarch 0.5.2-10.el7                    base    1.1 M
 xalan-j2                        noarch 2.7.1-23.el7                    base    1.9 M
 xerces-j2                       noarch 2.11.0-17.el7_0                 base    1.1 M
 xml-commons-apis                noarch 1.4.01-16.el7                   base    227 k
 xml-commons-resolver            noarch 1.2-15.el7                      base    108 k
 xmlrpc-c                        x86_64 1.32.5-1905.svn2451.el7         base    130 k
 xmlrpc-c-client                 x86_64 1.32.5-1905.svn2451.el7         base     32 k
 xorg-x11-font-utils             x86_64 1:7.5-20.el7                    base     87 k
 xorg-x11-fonts-Type1            noarch 7.5-9.el7                       base    521 k
 xpp3                            noarch 1.1.3.8-11.el7                  base    336 k
 xsom                            noarch 0-10.20110809svn.el7            base    380 k
 zip                             x86_64 3.0-10.el7                      base    260 k

Transaction Summary
======================================================================================
Install  4 Packages (+318 Dependent packages)

Total download size: 173 M
Installed size: 513 M
Is this ok [y/d/N]:
```

###Install Additional Packages

You may use an existing DNS host, but my preference is to have clients use the FreeIPA host. Prior to executng FreeIPA's setup, install ipa-server-dns, bind, and bind-dyndb-ldap.

```
# yum install ipa-server-dns bind bind-dyndb-ldap
```

Results

```
======================================================================================
 Package                Arch       Version                          Repository   Size
======================================================================================
Installing:
 bind                   x86_64     32:9.9.4-29.el7_2.3              updates     1.8 M
 bind-dyndb-ldap        x86_64     8.0-1.el7                        base        108 k
 ipa-server-dns         x86_64     4.2.0-15.0.1.el7.centos.6.1      updates      75 k
Installing for dependencies:
 bind-pkcs11            x86_64     32:9.9.4-29.el7_2.3              updates     293 k
 bind-pkcs11-libs       x86_64     32:9.9.4-29.el7_2.3              updates     1.1 M
 bind-pkcs11-utils      x86_64     32:9.9.4-29.el7_2.3              updates     194 k
 ldns                   x86_64     1.6.16-7.el7                     base        473 k
 opencryptoki           x86_64     3.2-5.el7_2                      updates      95 k
 opencryptoki-libs      x86_64     3.2-5.el7_2                      updates      31 k
 opencryptoki-swtok     x86_64     3.2-5.el7_2                      updates     120 k
 opendnssec             x86_64     1.4.7-3.el7                      base        436 k

Transaction Summary
======================================================================================
Install  3 Packages (+8 Dependent packages)

Total download size: 4.7 M
Installed size: 13 M
Is this ok [y/d/N]:
```

If using a virtualization solution, shutdown the host and create a snap before proceeding.

###DNSSEC Validation

Please review `http://www.freeipa.org/page/V4/DNSSEC_Support#Records_validation`. Per the article, there is a check at installation to verify if forwards support DNSSEC and if not, it will be disabled. That is not what happened in my experience. Also, DNSSEC validation for a domain without delegation results in broken name resolution when forwarding queries. Using the fix described below restored forwarded name resolution. In a production environment, delegate.

The article describes how to disable DNSSEC validation by editing `/etc/named.conf` and changing the value `options {dnssec-validation yes;}` to `options {dnssec-validation no;}`.

###Configure IPA Master Server

To begin the configuration of the IPA Master, use `ipa-server-install`.

```
login as: root
root@192.168.1.11's password:
Last login: Tue Jun  7 20:57:53 2016 from 192.168.22.207
[root@ds ~]# ipa-server-install

The log file for this installation can be found in /var/log/ipaserver-install.log
==============================================================================
This program will set up the IPA Server.

This includes:
  * Configure a stand-alone CA (dogtag) for certificate management
  * Configure the Network Time Daemon (ntpd)
  * Create and configure an instance of Directory Server
  * Create and configure a Kerberos Key Distribution Center (KDC)
  * Configure Apache (httpd)

To accept the default shown in brackets, press the Enter key.

WARNING: conflicting time&date synchronization service 'chronyd' will be disabled
in favor of ntpd

Do you want to configure integrated DNS (BIND)? [no]: yes

Enter the fully qualified domain name of the computer
on which you're setting up server software. Using the form
<hostname>.<domainname>
Example: master.example.com.


Server host name [ds.mydomain.net]:

Warning: skipping DNS resolution of host ds.mydomain.net
The domain name has been determined based on the host name.

Please confirm the domain name [mydomain.net]:

The kerberos protocol requires a Realm name to be defined.
This is typically the domain name converted to uppercase.

Please provide a realm name [MYDOMAIN.NET]:
Certain directory server operations require an administrative user.
This user is referred to as the Directory Manager and has full access
to the Directory for system management tasks and will be added to the
instance of directory server created for IPA.
The password must be at least 8 characters long.

Directory Manager password:
Password (confirm):

The IPA server requires an administrative user, named 'admin'.
This user is a regular system account used for IPA server administration.

IPA admin password:
Password (confirm):

Existing BIND configuration detected, overwrite? [no]: yes
Do you want to configure DNS forwarders? [yes]:
Enter an IP address for a DNS forwarder, or press Enter to skip: 192.168.69.1
DNS forwarder 192.168.69.1 added. You may add another.
Enter an IP address for a DNS forwarder, or press Enter to skip:
Checking DNS forwarders, please wait ...
Do you want to configure the reverse zone? [yes]:
Please specify the reverse zone name [1.168.192.in-addr.arpa.]:
Using reverse zone(s) 1.168.192.in-addr.arpa.

The IPA Master Server will be configured with:
Hostname:       ds.mydomain.net
IP address(es): 192.168.1.11
Domain name:    mydomain.net
Realm name:     MYDOMAIN.NET

BIND DNS server will be configured to serve IPA domain with:
Forwarders:    192.168.69.1
Reverse zone(s):  1.168.192.in-addr.arpa.

Continue to configure the system with these values? [no]: yes

The following operations may take some minutes to complete.
Please wait until the prompt is returned.

Configuring NTP daemon (ntpd)
  [1/4]: stopping ntpd
  [2/4]: writing configuration
  [3/4]: configuring ntpd to start on boot
  [4/4]: starting ntpd
Done configuring NTP daemon (ntpd).
Configuring directory server (dirsrv). Estimated time: 1 minute
  [1/42]: creating directory server user
  [2/42]: creating directory server instance
  [3/42]: adding default schema
  [4/42]: enabling memberof plugin
  [5/42]: enabling winsync plugin
  [6/42]: configuring replication version plugin
  [7/42]: enabling IPA enrollment plugin
  [8/42]: enabling ldapi
  [9/42]: configuring uniqueness plugin
  [10/42]: configuring uuid plugin
  [11/42]: configuring modrdn plugin
  [12/42]: configuring DNS plugin
  [13/42]: enabling entryUSN plugin
  [14/42]: configuring lockout plugin
  [15/42]: creating indices
  [16/42]: enabling referential integrity plugin
  [17/42]: configuring certmap.conf
  [18/42]: configure autobind for root
  [19/42]: configure new location for managed entries
  [20/42]: configure dirsrv ccache
  [21/42]: enable SASL mapping fallback
  [22/42]: restarting directory server
  [23/42]: adding default layout
  [24/42]: adding delegation layout
  [25/42]: creating container for managed entries
  [26/42]: configuring user private groups
  [27/42]: configuring netgroups from hostgroups
  [28/42]: creating default Sudo bind user
  [29/42]: creating default Auto Member layout
  [30/42]: adding range check plugin
  [31/42]: creating default HBAC rule allow_all
  [32/42]: adding entries for topology management
  [33/42]: initializing group membership
  [34/42]: adding master entry
  [35/42]: initializing domain level
  [36/42]: configuring Posix uid/gid generation
  [37/42]: adding replication acis
  [38/42]: enabling compatibility plugin
  [39/42]: activating sidgen plugin
  [40/42]: activating extdom plugin
  [41/42]: tuning directory server
  [42/42]: configuring directory to start on boot
Done configuring directory server (dirsrv).
Configuring certificate server (pki-tomcatd). Estimated time: 3 minutes 30 seconds
  [1/27]: creating certificate server user
  [2/27]: configuring certificate server instance
  [3/27]: stopping certificate server instance to update CS.cfg
  [4/27]: backing up CS.cfg
  [5/27]: disabling nonces
  [6/27]: set up CRL publishing
  [7/27]: enable PKIX certificate path discovery and validation
  [8/27]: starting certificate server instance
  [9/27]: creating RA agent certificate database
  [10/27]: importing CA chain to RA certificate database
  [11/27]: fixing RA database permissions
  [12/27]: setting up signing cert profile
  [13/27]: setting audit signing renewal to 2 years
  [14/27]: restarting certificate server
  [15/27]: requesting RA certificate from CA
  [16/27]: issuing RA agent certificate
  [17/27]: adding RA agent as a trusted user
  [18/27]: authorizing RA to modify profiles
  [19/27]: configure certmonger for renewals
  [20/27]: configure certificate renewals
  [21/27]: configure RA certificate renewal
  [22/27]: configure Server-Cert certificate renewal
  [23/27]: Configure HTTP to proxy connections
  [24/27]: restarting certificate server
  [25/27]: migrating certificate profiles to LDAP
  [26/27]: importing IPA certificate profiles
  [27/27]: adding default CA ACL
Done configuring certificate server (pki-tomcatd).
Configuring directory server (dirsrv). Estimated time: 10 seconds
  [1/3]: configuring ssl for ds instance
  [2/3]: restarting directory server
  [3/3]: adding CA certificate entry
Done configuring directory server (dirsrv).
Configuring Kerberos KDC (krb5kdc). Estimated time: 30 seconds
  [1/10]: adding sasl mappings to the directory
  [2/10]: adding kerberos container to the directory
  [3/10]: configuring KDC
  [4/10]: initialize kerberos container
  [5/10]: adding default ACIs
  [6/10]: creating a keytab for the directory
  [7/10]: creating a keytab for the machine
  [8/10]: adding the password extension to the directory
  [9/10]: starting the KDC
  [10/10]: configuring KDC to start on boot
Done configuring Kerberos KDC (krb5kdc).
Configuring kadmin
  [1/2]: starting kadmin
  [2/2]: configuring kadmin to start on boot
Done configuring kadmin.
Configuring ipa_memcached
  [1/2]: starting ipa_memcached
  [2/2]: configuring ipa_memcached to start on boot
Done configuring ipa_memcached.
Configuring ipa-otpd
  [1/2]: starting ipa-otpd
  [2/2]: configuring ipa-otpd to start on boot
Done configuring ipa-otpd.
Configuring the web interface (httpd). Estimated time: 1 minute
  [1/19]: setting mod_nss port to 443
  [2/19]: setting mod_nss protocol list to TLSv1.0 - TLSv1.2
  [3/19]: setting mod_nss password file
  [4/19]: enabling mod_nss renegotiate
  [5/19]: adding URL rewriting rules
  [6/19]: configuring httpd
  [7/19]: configure certmonger for renewals
  [8/19]: setting up ssl
  [9/19]: importing CA certificates from LDAP
  [10/19]: setting up browser autoconfig
  [11/19]: publish CA cert
  [12/19]: creating a keytab for httpd
  [13/19]: clean up any existing httpd ccache
  [14/19]: configuring SELinux for httpd
  [15/19]: create KDC proxy user
  [16/19]: create KDC proxy config
  [17/19]: enable KDC proxy
  [18/19]: restarting httpd
  [19/19]: configuring httpd to start on boot
Done configuring the web interface (httpd).
Applying LDAP updates
Upgrading IPA:
  [1/9]: stopping directory server
  [2/9]: saving configuration
  [3/9]: disabling listeners
  [4/9]: enabling DS global lock
  [5/9]: starting directory server
  [6/9]: upgrading server
  [7/9]: stopping directory server
  [8/9]: restoring configuration
  [9/9]: starting directory server
Done.
Restarting the directory server
Restarting the KDC
Configuring DNS (named)
  [1/12]: generating rndc key file
  [2/12]: adding DNS container
  [3/12]: setting up our zone
  [4/12]: setting up reverse zone
  [5/12]: setting up our own record
  [6/12]: setting up records for other masters
  [7/12]: adding NS record to the zones
  [8/12]: setting up CA record
  [9/12]: setting up kerberos principal
  [10/12]: setting up named.conf
  [11/12]: configuring named to start on boot
  [12/12]: changing resolv.conf to point to ourselves
Done configuring DNS (named).
Configuring DNS key synchronization service (ipa-dnskeysyncd)
  [1/7]: checking status
  [2/7]: setting up bind-dyndb-ldap working directory
  [3/7]: setting up kerberos principal
  [4/7]: setting up SoftHSM
  [5/7]: adding DNSSEC containers
  [6/7]: creating replica keys
  [7/7]: configuring ipa-dnskeysyncd to start on boot
Done configuring DNS key synchronization service (ipa-dnskeysyncd).
Restarting ipa-dnskeysyncd
Restarting named
Restarting the web server
==============================================================================
Setup complete

Next steps:
        1. You must make sure these network ports are open:
                TCP Ports:
                  * 80, 443: HTTP/HTTPS
                  * 389, 636: LDAP/LDAPS
                  * 88, 464: kerberos
                  * 53: bind
                UDP Ports:
                  * 88, 464: kerberos
                  * 53: bind
                  * 123: ntp

        2. You can now obtain a kerberos ticket using the command: 'kinit admin'
           This ticket will allow you to use the IPA tools (e.g., ipa user-add)
           and the web user interface.

Be sure to back up the CA certificates stored in /root/cacert.p12
These files are required to create replicas. The password for these
files is the Directory Manager password
[root@ds ~]#
```

Review FreeIPA services by first obtaining a kerberos ticket using `kinit admin` then the password you provided during the installation. Then execute `ipactl status`.

```
# ipactl status
Directory Service: RUNNING
krb5kdc Service: RUNNING
kadmin Service: RUNNING
named Service: RUNNING
ipa_memcached Service: RUNNING
httpd Service: RUNNING
pki-tomcatd Service: RUNNING
ipa-otpd Service: RUNNING
ipa-dnskeysyncd Service: RUNNING
ipa: INFO: The ipactl command was successful
```

***

*Warning!*

If you reboot after the IPA server installation and experience DNS resolution failures using forwarders, see the section above titled "DNSSEC Validation."
*** 

##FreeIPA Replica

###Replica Server Build

Complete the above build up to "Configure IPA Master Server." Do not execute `ipa-server-install`. After the package installs, update `/etc/resolv.conf` resolve against the Master, 192.168.1.11. Restart the host to effect changes.

###Replica Preparation

On the FreeIPA Master, host ds, execute:

```
# ipa-replica-prepare ds2.mydomain.net --ip-address 192.168.1.12
```

When prompted, provide the 'Directory Manager' password.

Results

```
[root@ds ~]# ipa-replica-prepare ds2.mydomain.net --ip-address 192.168.1.12
Directory Manager (existing master) password:

Preparing replica for ds2.mydomain.net from ds.mydomain.net
Creating SSL certificate for the Directory Server
Creating SSL certificate for the dogtag Directory Server
Saving dogtag Directory Server port
Creating SSL certificate for the Web Server
Exporting RA certificate
Copying additional files
Finalizing configuration
Packaging replica information into /var/lib/ipa/replica-info-ds2.mydomain.net.gpg
WAdding DNS records for ds2.mydomain.net
Waiting for ds2.mydomain.net. A or AAAA record to be resolvable
This can be safely interrupted (Ctrl+C)
The ipa-replica-prepare command was successful
```

Copy the resulting file to the IPA Replica and place it in `/var/lib/ipa`. In addition, copy the cacert.p12 from the IPA Master /root/cacert.p12 to the IPA Replica /root/cacert.p12. 

##Configure FreeIPA Replica Server

To begin the configuration of the FreeIPA Replica, use `ipa-replica-install` using the syntax below:

```
# ipa-replica-install /var/lib/ipa/replica-info-ds2.mydomain.net.gpg --ip-address 192.168.1.12 --mkhomedir --setup-ca --setup-dns --forwarder 192.168.69.1
```

Results

```
# ipa-replica-install /var/lib/ipa/replica-info-ds2.mydomain.net.gpg --ip-address 192.168.1.12 --mkhomedir --setup-ca --setup-dns --forwarder 192.168.69.1
WARNING: conflicting time&date synchronization service 'chronyd' will
be disabled in favor of ntpd

Directory Manager (existing master) password:

Existing BIND configuration detected, overwrite? [no]: yes
Checking DNS forwarders, please wait ...
Using reverse zone(s) 1.168.192.in-addr.arpa.
Run connection check to master
Check connection from replica to remote master 'ds.mydomain.net':
   Directory Service: Unsecure port (389): OK
   Directory Service: Secure port (636): OK
   Kerberos KDC: TCP (88): OK
   Kerberos Kpasswd: TCP (464): OK
   HTTP Server: Unsecure port (80): OK
   HTTP Server: Secure port (443): OK

The following list of ports use UDP protocol and would need to be
checked manually:
   Kerberos KDC: UDP (88): SKIPPED
   Kerberos Kpasswd: UDP (464): SKIPPED

Connection from replica to master is OK.
Start listening on required ports for remote master check
Get credentials to log in to remote master
admin@MYDOMAIN.NET password:

Check SSH connection to remote master
Execute check on remote master
Check connection from master to remote replica 'ds2.mydomain.net':
   Directory Service: Unsecure port (389): OK
   Directory Service: Secure port (636): OK
   Kerberos KDC: TCP (88): OK
   Kerberos KDC: UDP (88): OK
   Kerberos Kpasswd: TCP (464): OK
   Kerberos Kpasswd: UDP (464): OK
   HTTP Server: Unsecure port (80): OK
   HTTP Server: Secure port (443): OK

Connection from master to replica is OK.

Connection check OK
Adding [192.168.1.12 ds2.mydomain.net] to your /etc/hosts file
Configuring NTP daemon (ntpd)
  [1/4]: stopping ntpd
  [2/4]: writing configuration
  [3/4]: configuring ntpd to start on boot
  [4/4]: starting ntpd
Done configuring NTP daemon (ntpd).
Configuring directory server (dirsrv). Estimated time: 1 minute
  [1/38]: creating directory server user
  [2/38]: creating directory server instance
  [3/38]: adding default schema
  [4/38]: enabling memberof plugin
  [5/38]: enabling winsync plugin
  [6/38]: configuring replication version plugin
  [7/38]: enabling IPA enrollment plugin
  [8/38]: enabling ldapi
  [9/38]: configuring uniqueness plugin
  [10/38]: configuring uuid plugin
  [11/38]: configuring modrdn plugin
  [12/38]: configuring DNS plugin
  [13/38]: enabling entryUSN plugin
  [14/38]: configuring lockout plugin
  [15/38]: creating indices
  [16/38]: enabling referential integrity plugin
  [17/38]: configuring ssl for ds instance
  [18/38]: configuring certmap.conf
  [19/38]: configure autobind for root
  [20/38]: configure new location for managed entries
  [21/38]: configure dirsrv ccache
  [22/38]: enable SASL mapping fallback
  [23/38]: restarting directory server
  [24/38]: setting up initial replication
Starting replication, please wait until this has completed.
Update in progress, 3 seconds elapsed
Update succeeded

  [25/38]: updating schema
  [26/38]: setting Auto Member configuration
  [27/38]: enabling S4U2Proxy delegation
  [28/38]: importing CA certificates from LDAP
  [29/38]: initializing group membership
  [30/38]: adding master entry
  [31/38]: initializing domain level
  [32/38]: configuring Posix uid/gid generation
  [33/38]: adding replication acis
  [34/38]: enabling compatibility plugin
  [35/38]: activating sidgen plugin
  [36/38]: activating extdom plugin
  [37/38]: tuning directory server
  [38/38]: configuring directory to start on boot
Done configuring directory server (dirsrv).
Configuring certificate server (pki-tomcatd). Estimated time: 3 minutes 30 seconds
  [1/23]: creating certificate server user
  [2/23]: configuring certificate server instance
  [3/23]: stopping certificate server instance to update CS.cfg
  [4/23]: backing up CS.cfg
  [5/23]: disabling nonces
  [6/23]: set up CRL publishing
  [7/23]: enable PKIX certificate path discovery and validation
  [8/23]: starting certificate server instance
  [9/23]: creating RA agent certificate database
  [10/23]: importing CA chain to RA certificate database
  [11/23]: fixing RA database permissions
  [12/23]: setting up signing cert profile
  [13/23]: setting audit signing renewal to 2 years
  [14/23]: importing RA certificate from PKCS #12 file
  [15/23]: authorizing RA to modify profiles
  [16/23]: configure certmonger for renewals
  [17/23]: configure certificate renewals
  [18/23]: configure Server-Cert certificate renewal
  [19/23]: Configure HTTP to proxy connections
  [20/23]: restarting certificate server
  [21/23]: migrating certificate profiles to LDAP
  [22/23]: importing IPA certificate profiles
  [23/23]: adding default CA ACL
Done configuring certificate server (pki-tomcatd).
Restarting the directory and certificate servers
Configuring Kerberos KDC (krb5kdc). Estimated time: 30 seconds
  [1/8]: adding sasl mappings to the directory
  [2/8]: configuring KDC
  [3/8]: creating a keytab for the directory
  [4/8]: creating a keytab for the machine
  [5/8]: adding the password extension to the directory
  [6/8]: enable GSSAPI for replication
  [7/8]: starting the KDC
  [8/8]: configuring KDC to start on boot
Done configuring Kerberos KDC (krb5kdc).
Configuring kadmin
  [1/2]: starting kadmin
  [2/2]: configuring kadmin to start on boot
Done configuring kadmin.
Configuring ipa_memcached
  [1/2]: starting ipa_memcached
  [2/2]: configuring ipa_memcached to start on boot
Done configuring ipa_memcached.
Configuring the web interface (httpd). Estimated time: 1 minute
  [1/18]: setting mod_nss port to 443
  [2/18]: setting mod_nss protocol list to TLSv1.0 - TLSv1.2
  [3/18]: setting mod_nss password file
  [4/18]: enabling mod_nss renegotiate
  [5/18]: adding URL rewriting rules
  [6/18]: configuring httpd
  [7/18]: configure certmonger for renewals
  [8/18]: setting up ssl
  [9/18]: importing CA certificates from LDAP
  [10/18]: publish CA cert
  [11/18]: creating a keytab for httpd
  [12/18]: clean up any existing httpd ccache
  [13/18]: configuring SELinux for httpd
  [14/18]: create KDC proxy user
  [15/18]: create KDC proxy config
  [16/18]: enable KDC proxy
  [17/18]: restarting httpd
  [18/18]: configuring httpd to start on boot
Done configuring the web interface (httpd).
Configuring ipa-otpd
  [1/2]: starting ipa-otpd
  [2/2]: configuring ipa-otpd to start on boot
Done configuring ipa-otpd.
Applying LDAP updates
Upgrading IPA:
  [1/9]: stopping directory server
  [2/9]: saving configuration
  [3/9]: disabling listeners
  [4/9]: enabling DS global lock
  [5/9]: starting directory server
  [6/9]: upgrading server
  [7/9]: stopping directory server
  [8/9]: restoring configuration
  [9/9]: starting directory server
Done.
Restarting the directory server
Restarting the KDC
Configuring DNS (named)
  [1/9]: generating rndc key file
  [2/9]: setting up reverse zone
  [3/9]: setting up our own record
  [4/9]: adding NS record to the zones
  [5/9]: setting up CA record
  [6/9]: setting up kerberos principal
  [7/9]: setting up named.conf
  [8/9]: configuring named to start on boot
  [9/9]: changing resolv.conf to point to ourselves
Done configuring DNS (named).
Configuring DNS key synchronization service (ipa-dnskeysyncd)
  [1/7]: checking status
  [2/7]: setting up bind-dyndb-ldap working directory
  [3/7]: setting up kerberos principal
  [4/7]: setting up SoftHSM
  [5/7]: adding DNSSEC containers
  [6/7]: creating replica keys
  [7/7]: configuring ipa-dnskeysyncd to start on boot
Done configuring DNS key synchronization service (ipa-dnskeysyncd).
Restarting ipa-dnskeysyncd
Restarting named

Global DNS configuration in LDAP server is empty
You can use 'dnsconfig-mod' command to set global DNS options that
would override settings in local named.conf files

Restarting the web server
```

###Time
Verify your system date and time use `# ntpdc -c sysinfo`. Kerberos authentication will fail if time drift is off (+ or -) by 5 minutes.

###`/etc/resolv.conf`
Update resolv.conf to use a secondary and if available tertiary FreeIPA DNS host within the same realm. Use 127.0.0.1 as primary then add the FreeIPA replica as the secondary to the FreeIPA Master and vice versus as the secondar on they replica. 


##Next
Next article in the series is X. 


---SCRATCH---
##References

Master & Requirements

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Linux_Domain_Identity_Authentication_and_Policy_Guide/pt01.html

Replica

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Linux_Domain_Identity_Authentication_and_Policy_Guide/Setting_up_IPA_Replicas.html

## FreeIPA 'admin' Account

###Password Reset

```
ovirt-aaa-jdbc-tool user password-reset admin --password-valid-to='yyyy-MM-dd hh:mm:ssZ'
```

###Unlock Account

```
ovirt-aaa-jdbc-tool user unlock admin
```