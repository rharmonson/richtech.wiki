# CentOS 6 and 7 & Virtualization with VMware = open-vm-tools

If you have been following my wiki posts, you will have seen me use three different methods to install VMware's tools or drivers for use with CentOS and VMware Workstation or ESXi. One of my challenges has been determining which method is best. Well, as of today I feel confident I have made a decision and will stick with it. Use open-vm-tools!

I identified two items that resulted with me selecting the use of open-vm-tools versus tools via VMware vCenter, VMware Workstation, or VMware yum repository moving forward.

1. As of RHEL / CentOS 7, open-vm-tools is part of the base repository. Previously, I used EPEL and still do for 6.
1. It is officially supported by VMware, has a smaller footprint than VMware Tools, and you can update it using the same process you use to update the operating system packages.

Here is VMware [KB2073803](http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2073803) stating the benefits of using open-vm-tools and that it is supported: `http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2073803`