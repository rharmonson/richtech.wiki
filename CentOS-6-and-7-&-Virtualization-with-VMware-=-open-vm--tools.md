# CentOS 6 and 7 & Virtualization with VMware = open-vm-tools

If you have been following my wiki posts, you will have seen me use three different methods to instal tools or drivers for use with CentOS and VMware Workstation or ESXi. One of my challenges has been determining which method is best. Well, as of today, I feel confident I have made a decision and will stick with it.

I identified two items that resulted with me selecting the use of open-vm-tools versus tools via VMware vCenter, VMware Workstation, or VMware yum repository moving forward.

1. As of RHEL / CentOS 7, open-vm-tools is part of the base repository. Previously, I used EPEL and still do for 6.
1. Second, it is officially supported by VMware, smaller footprint, and, well, open source. Here is my supporting evidence `http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2073803`