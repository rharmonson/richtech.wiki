#[DRAFT]Virtualization Services with oVirt 3.6 and oVirt Engine Appliance

Article 8 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
March 20, 2016

**Series authoring in-progress**

Return for updates!
***

##oVirt 3.6

Before beginning, you may want to take out some time to review the section below titled <i>References</i>. It is not a requirement, but may be useful to bookmark them for later reading.

###oVirt Repository

Execute the following to install the oVirt Yum Repository.

```
# yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm
```

###Hosted Engine Package

Install the hosted engine package and tmux.

```
# yum install -y ovirt-hosted-engine-setup tmux
```


***
**HTTPS Error 404**
If you receive a 404 error with `Retrieving key from https://download.gluster.org/pub/gluster/glusterfs/LATEST/pub.key`, import the key using rpm and the syntax given below:

```
# rpm --import https://download.gluster.org/pub/gluster/glusterfs/LATEST/rsa.pub
```
*** 


GPG key retrieval failed: [Errno 14] HTTPS Error 404 - Not Found



###oVirt Engine Appliance Package

```
# yum install -y ovirt-engine-appliance
```

Results with

```
Transaction Summary
=================================================================================
Install  1 Package (+349 Dependent packages)

Total download size: 102 M
Installed size: 326 M
Is this ok [y/d/N]:
```

###References

* http://www.ovirt.org/Architecture
* http://www.ovirt.org/Quick_Start_Guide
* http://www.ovirt.org/Features/Self_Hosted_Engine
* http://www.ovirt.org/Hosted_Engine_Console
* http://community.redhat.com/blog/2014/10/up-and-running-with-ovirt-3-5/
* http://community.redhat.com/blog/2014/11/up-and-running-with-ovirt-3-5-part-two/

##Next
Next article in the series is [x](x). 
