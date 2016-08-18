#Fedora 24 Minimal Base Installation Guide

I use the same process for Fedora 24 as CentOS 7.2.1511 with a few exceptions.

* Do not setup the EPEL repository
* After the removal of firewalld, must enable network service using `systemctl enable network`

Follow the guide found here:

https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide