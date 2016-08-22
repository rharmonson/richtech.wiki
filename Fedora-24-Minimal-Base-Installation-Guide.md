#Fedora 24 Minimal Base Installation Guide

I use the same process for Fedora 24 as CentOS 7.2.1511 with a few exceptions.

* Disable 'predictable network names' *feature* following the instructions below.
* Do not setup the EPEL nor oVirt repositories, for packages exist in Fedora repository
* After the removal of firewalld, enable network service using `systemctl enable network`

**Fedora & Predictable Network Names**

During installation, select <tab> and append kernel parameters net.ifnames and biosdevname.

```
vmlinuz .. net.ifnames=0 biosdevname=0
```

**CentOS 7.2.1511 Guide**

https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide