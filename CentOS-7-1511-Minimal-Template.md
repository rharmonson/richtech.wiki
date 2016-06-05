#CentOS 7 1511 Minimal Template

The purpose of this article is to describe the process to create a CentOS 7 1511 Minimal template for cloning. There are a great many documents describing the process incorrectly.

##Process
1. Remove SSH host keys
2. Remove hostname
3. Clear machine-id; deletion is problematic next boot
4. Remove systemid if present
5. Edit ifcfg-eth0 to remove references to UUID and any distinguishing information
6. Shutdown the virtual machine and convert to a template
7. Deploy virtual machine using template
8. Power-on
9. Update root password if necessary
10. Update hostname and ifcfg-eth0
11. Reboot

##Execute
1. # rm -rf /etc/ssh/ssh_host_*
2. # rm /etc/hostname
3. # > /etc/machine-id
4. # rm /etc/rhn/systemid
5. # vi /etc/sysconfig/network-scripts/ifcfg-eth0
6. # poweroff
7. Convert to template and ready for cloning

##Results
1. # ll /etc/ssh/ssh_host_*
2. # cat /etc/hostname
3. # cat /etc/machine-id
4. # cat /etc/sysconfig/network-scripts/ifcfg-eth0

##Finish
1. # passwd
2. # echo "server.mydomain.dom" > /etc/hostname
3. Edit ifcfg-eth0 as desired
4. Reboot