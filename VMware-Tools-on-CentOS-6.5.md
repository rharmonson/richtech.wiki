# VMware Tools on CentOS 6.5

## Install repository keys

```# rpm --import http://packages.vmware.com/tools/keys/VMWARE-PACKAGING-GPG-DSA-KEY.pub```

```# rpm --import http://packages.vmware.com/tools/keys/VMWARE-PACKAGING-GPG-RSA-KEY.pub```

## Create repository file
Execute the following to create a repo file.

```echo -e "[vmware-tools]\nname=VMware Tools\nbaseurl=http://packages.vmware.com\
/tools/esx/5.5latest/rhel6/\$basearch\nenabled=1\ngpgcheck=1" > /etc/yum.repos.d\
/vmware-tools.repo```

Using cat, you can review the results

```# cat /etc/yum.repos.d/vmware-tools.repo

[vmware-tools]
name=VMware Tools
baseurl=http://packages.vmware.com/tools/esx/5.5latest/rhel6/$basearch
enabled=1
gpgcheck=1```

Install VMware Tools
In my case I am installing on a server without X11 graphical interface so this is the minimum install:

```# yum -y install vmware-tools-esx-nox```

If you are installing on a workstation or server with X11 installed and would like the VMware display adapter and mouse drivers loaded use this command:

```# yum -y install vmware-tools-esx```

## Done!
Reboot the system to utilize the new drivers.

```# reboot```