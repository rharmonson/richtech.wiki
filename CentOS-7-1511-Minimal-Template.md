#CentOS 7 1511 Minimal Template

The purpose of this article is to describe the process to create a CentOS 7 1511 Minimal template for cloning. There are a great many documents describing the process incorrectly.

Complete you base installation and configuration before moving completing the tasks described in this article. My base installation guide for CentOS 7 1511 can be found here:

```
[https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide](https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide)
```

##Process
1. Install or remove applications including ovirt-guest-agent-common or open-vm-tools or vmware-tools
1. Remove SSH host keys
1. Remove hostname
1. Clear machine-id; deletion is problematic next boot
1. Remove systemid if present
1. Edit ifcfg-eth0 to remove references to UUID and any distinguishing information
1. Shutdown the virtual machine and convert to a template
1. Deploy virtual machine using template
1. Power-on
1. Update root password if necessary
1. Update hostname and ifcfg-eth0
1. Reboot

##Execute
1. # rm -rf /etc/ssh/ssh_host_*
1. # rm /etc/hostname
1. # > /etc/machine-id
1. # rm /etc/rhn/systemid
1. # vi /etc/sysconfig/network-scripts/ifcfg-eth0
1. # poweroff
1. Convert to template and ready for cloning

##Results
1. # ll /etc/ssh/ssh_host_*
1. # cat /etc/hostname
1. # cat /etc/machine-id
1. # cat /etc/sysconfig/network-scripts/ifcfg-eth0

##Finish
1. # passwd
1. # echo "server.mydomain.dom" > /etc/hostname
1. Edit ifcfg-eth0 as desired
1. Reboot

***
*oVirt Guest Agent*

1. Install oVirt Repository `yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm`
1. Install agent `yum install ovirt-guest-agent-common`
1. Enable service `systemctl enable ovirt-guest-agent` (service is enabled on installation of the rpm)
1. Start service `systemctl start ovirt-guest-agent` (or reboot)

***


***
*Next Revision*

1. ovirt repository
1. yum install ovirt-guest-agent-common
1. yum install iptables-services

```
# yum install iptables-services
# systemctl enable iptables
# systemctl start iptables
# iptables-restored < [file]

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
