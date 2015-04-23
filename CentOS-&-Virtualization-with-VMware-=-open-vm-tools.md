# open-vm-tools

I have three methods of installing tools or drivers for use with CentOS and VMware Workstation and ESXi. One of my challenges has been determine which method is best and sticking with it.

Recently, I identified two items that resulted with me selecting the use of open-vm-tools versus tools via VMware vCenter, VMware Workstation, or VMware yum repository moving forward.

1. As of RHEL / CentOS 7, open-vm-tools is part of the base repository. Previously, I used EPEL.
1. Second, it is officially supported by VMware, smaller footprint, and, well, open source. Here is my supporting evidence `http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2073803`