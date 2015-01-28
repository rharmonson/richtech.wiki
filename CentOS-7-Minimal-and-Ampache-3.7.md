# (DRAFT)CentOS 7 Minimal & Ampache 3.7


1. Complete CentOS 7.0 Minimal installation
1. EPEL Repo
```
# rpm --import https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-7
# yum -y install http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
```
1. nux-desktop Repo
```
rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
yum -y install http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
```

1. Virtual Machine: VM Tools
```
# yum -y install open-vm-tools; reboot
```