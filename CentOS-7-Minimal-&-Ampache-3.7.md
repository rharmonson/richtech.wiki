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

##Virtual Machine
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

##Update
Before moving forward with installation solution specific packages, update the operating system.
```
# yum update
```