>[Table of Contents](https://github.com/rharmonson/richtech/wiki/VMWare-NSX-Lab-for-the-VCP-NV-Exam)

# (DRAFT)VMware NSX Lab Part 7: vCenter Server Appliance
vCenter is the glue for most of VMware products and provides a number of enhancement for Enterprise users that are absent with the use of only ESXi and the vSphere client. It is, also, a prerequisite for VMware NSX.

The URL below provides an excellent tutorial and video for deploying vCenter Server Appliance (vCSA). Prior to deploying, you may want to review the best practices in the second link. It provides details for both vCenter Server and vCenter Server Appliance so not all the information is applicable to the appliance.

* [vCenter Server Appliance Installation](http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2007619)

* [vCenter Server 5.5 Best Practices](http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2052334)

## DHCP?
If following this guide, DHCP is configured and the deployment should be go smoothly, however, if you did not setup DHCP, advise doing so before moving forward. It can be an absolute nuisance otherwise. Not required but not covered here.

## Initial Configuration
On connecting with your browser to the vCenter Server Appliance (vCSA) using `https://<hostname-or-IP:5480`, you will be presented with a wizard. Cancel it. Prior to using the wizard, I prefer to configure a number of settings.

### Configure Network Settings
