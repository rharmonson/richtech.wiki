# (DRAFT)CentOS 7 Minimal & Ampache 3.7
Building Ampache 3.7 on CentOS 7 using MariaDB, Apache (or NGINX?), and PHP5

## Base OS Installation, Repos, and Configuration
Complete the CentOS 7.0 Minimal installation

Did you configure and/or enable the network interface during installation? You can review you current interfaces using `ip addr`. If not, use `nmtui` to update IPv4, DNS, routes, etc.

Setup yum repositories needed for this installation as of January 27, 2015.

### EPEL Repo
```
# rpm --import https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-7
# yum -y install http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
```

Results:
```
Dependencies Resolved

================================================================================
 Package            Arch         Version   Repository                      Size
================================================================================
Installing:
 epel-release       noarch       7-5       /epel-release-7-5.noarch        24 k

Transaction Summary
================================================================================
Install  1 Package

```

### nux-desktop Repo
```
# rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
# yum -y install http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
```

Results:
```
Dependencies Resolved

================================================================================
 Package        Arch   Version     Repository                              Size
================================================================================
Installing:
 nux-dextop-release
                noarch 0-5.el7.nux /nux-dextop-release-0-5.el7.nux.noarch 3.5 k

Transaction Summary
================================================================================
Install  1 Package

```

###Virtual Machine
If using a virtual machine, it is advisable to install Open VM Tools. You may receive a "power-on script" error unless `ifconfig` is installed which, oddly, is not installed by default with CentOS 7 Minimal, thus "net-tools" as part of the yum installation.
```
# yum -y install open-vm-tools net-tools; reboot
```

Results:
```
Dependencies Resolved

================================================================================
 Package            Arch        Version                         Repository
                                                                           Size
================================================================================
Installing:
 net-tools          x86_64      2.0-0.17.20131004git.el7        base      304 k
 open-vm-tools      x86_64      9.4.0-3.el7                     base      429 k
Installing for dependencies:
 libdnet            x86_64      1.12-13.1.el7                   base       31 k
 libicu             x86_64      50.1.2-11.el7                   base      6.9 M

Transaction Summary
================================================================================
Install  2 Packages (+2 Dependent packages)

```

###Update
Before moving forward with installation solution specific packages, update the operating system.
```
# yum -y update; reboot
```

Results:
```
Dependencies Resolved

================================================================================
 Package                   Arch   Version                         Repository
                                                                           Size
================================================================================
Installing:
 kernel                    x86_64 3.10.0-123.13.2.el7             updates  29 M
Updating:
 NetworkManager            x86_64 1:0.9.9.1-29.git20140326.4dba720.el7_0
                                                                  updates 1.4 M
 NetworkManager-glib       x86_64 1:0.9.9.1-29.git20140326.4dba720.el7_0
                                                                  updates 370 k
 NetworkManager-tui        x86_64 1:0.9.9.1-29.git20140326.4dba720.el7_0
                                                                  updates 191 k
 bash                      x86_64 4.2.45-5.el7_0.4                updates 1.0 M
 bind-libs-lite            x86_64 32:9.9.4-14.el7_0.1             updates 711 k
 bind-license              noarch 32:9.9.4-14.el7_0.1             updates  79 k
 ca-certificates           noarch 2014.1.98-70.0.el7_0            updates 387 k
 centos-release            x86_64 7-0.1406.el7.centos.2.5         updates  21 k
 dhclient                  x86_64 12:4.2.5-27.el7.centos.2        updates 276 k
 dhcp-common               x86_64 12:4.2.5-27.el7.centos.2        updates 170 k
 dhcp-libs                 x86_64 12:4.2.5-27.el7.centos.2        updates 126 k
 dracut                    x86_64 033-161.el7_0.173               updates 297 k
 dracut-config-rescue      x86_64 033-161.el7_0.173               updates  42 k
 dracut-network            x86_64 033-161.el7_0.173               updates  79 k
 ethtool                   x86_64 2:3.8-4.el7_0                   updates 108 k
 glibc                     x86_64 2.17-55.el7_0.5                 updates 3.6 M
 glibc-common              x86_64 2.17-55.el7_0.5                 updates  11 M
 gnutls                    x86_64 3.1.18-10.el7_0                 updates 609 k
 initscripts               x86_64 9.49.17-1.el7_0.1               updates 422 k
 iwl100-firmware           noarch 39.31.5.1-35.el7_0              updates 143 k
 iwl1000-firmware          noarch 1:39.31.5.1-35.el7_0            updates 207 k
 iwl105-firmware           noarch 18.168.6.1-35.el7_0             updates 228 k
 iwl135-firmware           noarch 18.168.6.1-35.el7_0             updates 237 k
 iwl2000-firmware          noarch 18.168.6.1-35.el7_0             updates 230 k
 iwl2030-firmware          noarch 18.168.6.1-35.el7_0             updates 239 k
 iwl3160-firmware          noarch 22.0.7.0-35.el7_0               updates 507 k
 iwl3945-firmware          noarch 15.32.2.9-35.el7_0              updates  82 k
 iwl4965-firmware          noarch 228.61.2.24-35.el7_0            updates  95 k
 iwl5000-firmware          noarch 8.83.5.1_1-35.el7_0             updates 288 k
 iwl5150-firmware          noarch 8.24.2.2-35.el7_0               updates 140 k
 iwl6000-firmware          noarch 9.221.4.1-35.el7_0              updates 160 k
 iwl6000g2a-firmware       noarch 17.168.5.3-35.el7_0             updates 303 k
 iwl6000g2b-firmware       noarch 17.168.5.2-35.el7_0             updates 304 k
 iwl6050-firmware          noarch 41.28.5.1-35.el7_0              updates 236 k
 iwl7260-firmware          noarch 22.0.7.0-35.el7_0               updates 532 k
 json-c                    x86_64 0.11-4.el7_0                    updates  31 k
 kernel-tools              x86_64 3.10.0-123.13.2.el7             updates 683 k
 kernel-tools-libs         x86_64 3.10.0-123.13.2.el7             updates 622 k
 kexec-tools               x86_64 2.0.4-32.el7.centos.5           updates 321 k
 libdb                     x86_64 5.3.21-17.el7_0.1               updates 718 k
 libdb-utils               x86_64 5.3.21-17.el7_0.1               updates 101 k
 libertas-sd8686-firmware  noarch 20140804-0.1.git6bce2b0.el7_0   updates 107 k
 libertas-sd8787-firmware  noarch 20140804-0.1.git6bce2b0.el7_0   updates 311 k
 libertas-usb8388-firmware noarch 2:20140804-0.1.git6bce2b0.el7_0 updates 107 k
 libgcc                    x86_64 4.8.2-16.2.el7_0                updates  86 k
 libgomp                   x86_64 4.8.2-16.2.el7_0                updates 119 k
 libgudev1                 x86_64 208-11.el7_0.6                  updates  48 k
 libpcap                   x86_64 14:1.5.3-3.el7_0.1              updates 137 k
 libstdc++                 x86_64 4.8.2-16.2.el7_0                updates 288 k
 libtasn1                  x86_64 3.3-5.el7_0                     updates 316 k
 libxml2                   x86_64 2.9.1-5.el7_0.1                 updates 664 k
 linux-firmware            noarch 20140804-0.1.git6bce2b0.el7_0   updates  21 M
 lzo                       x86_64 2.06-6.el7_0.2                  updates  59 k
 mariadb-libs              x86_64 1:5.5.40-2.el7_0                updates 753 k
 microcode_ctl             x86_64 2:2.1-7.1.el7_0.2               updates 490 k
 nspr                      x86_64 4.10.6-1.el7_0                  updates 125 k
 nss                       x86_64 3.16.2.3-2.el7_0                updates 826 k
 nss-softokn               x86_64 3.16.2.3-1.el7_0                updates 299 k
 nss-softokn-freebl        x86_64 3.16.2.3-1.el7_0                updates 191 k
 nss-sysinit               x86_64 3.16.2.3-2.el7_0                updates  50 k
 nss-tools                 x86_64 3.16.2.3-2.el7_0                updates 474 k
 nss-util                  x86_64 3.16.2.3-1.el7_0                updates  70 k
 openssl                   x86_64 1:1.0.1e-34.el7_0.7             updates 706 k
 openssl-libs              x86_64 1:1.0.1e-34.el7_0.7             updates 942 k
 policycoreutils           x86_64 2.2.5-11.el7_0.1                updates 801 k
 rpm                       x86_64 4.11.1-18.el7_0                 updates 1.1 M
 rpm-build-libs            x86_64 4.11.1-18.el7_0                 updates 100 k
 rpm-libs                  x86_64 4.11.1-18.el7_0                 updates 268 k
 rpm-python                x86_64 4.11.1-18.el7_0                 updates  75 k
 rsyslog                   x86_64 7.4.7-7.el7_0                   updates 556 k
 selinux-policy            noarch 3.12.1-153.el7_0.13             updates 341 k
 selinux-policy-targeted   noarch 3.12.1-153.el7_0.13             updates 3.8 M
 systemd                   x86_64 208-11.el7_0.6                  updates 2.6 M
 systemd-libs              x86_64 208-11.el7_0.6                  updates 154 k
 systemd-sysv              x86_64 208-11.el7_0.6                  updates  36 k
 tuned                     noarch 2.3.0-11.el7_0.3                updates 145 k
 tzdata                    noarch 2014j-1.el7_0                   updates 434 k
 wpa_supplicant            x86_64 1:2.0-13.el7_0                  updates 801 k
 yum-plugin-fastestmirror  noarch 1.1.31-25.el7_0                 updates  28 k

Transaction Summary
================================================================================
Install   1 Package
Upgrade  79 Packages

```

## Ampache Requirements
Requirements as described here:
https://github.com/ampache/ampache#requirements
>
* A web server. All of the following have been used, though Apache
receives the most testing:
    * Apache
    * lighttpd
    * nginx
    * IIS
>
* PHP 5.4 or greater.
>
* PHP modules:
    * PDO
    * PDO_MYSQL
    * hash
    * session
    * json
    * simplexml (This is not strictly necessary, but may result in a better experience.)
    * curl (This is not strictly necessary, but may result in a better experience.)
>
* MySQL 5.x

* MySQL Database 5.x:
A bit of a departure, but I am going to use MariaDB versus MySQL. MariaDB is in-place replacement for MySQL. 
    * mariadb
    * mariadb-server  

* Web Services:
    * httpd (aka Apache)

* PHP 5.4:
    * php
    * php-common
    * php-mcrypt
    * php-pdo
    * php-cli
    * php-mysql
    * php-gd
    * php-xml

* Encryption:
    * libmcrypt

* (de)codec/r:
    * ffmpeg

Note: curl, json, and libxml2 are installed by default for CentOS 7 Minimal installation.
Note: php-common provides many of the requirements including but not limited to php-hash and php-session.
Note: many of the packages below are inter-dependent but for clarity, I specify them.

Execute the following:
```
# yum -y install mariadb mariadb-server httpd php php-common php-mcrypt php-pdo php-cli php-mysql php-gd php-xml libmcrypt ffmpeg
```

