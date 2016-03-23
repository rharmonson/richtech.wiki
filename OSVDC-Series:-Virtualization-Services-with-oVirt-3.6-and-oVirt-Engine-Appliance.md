#[DRAFT]Virtualization Services with oVirt 3.6 and oVirt Engine Appliance

Article 8 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
March 22, 2016

**Series authoring in-progress**

Return for updates!
***

##oVirt 3.6

Before beginning, you may want to take out some time to review the section below titled <i>References</i>. It is not a requirement, but may be useful to bookmark them for later reading.

Begin by authenticating via console or SSH to the first Compute host with root credentials. 

###oVirt Repository

Execute the following to install the oVirt Yum Repository.

```
# yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm
```

###Hosted Engine Package

Install the hosted engine package.

```
# yum install -y ovirt-hosted-engine-setup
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

***
**HTTPS Error 404**

If you receive a 404 error when `Retrieving key from https://download.gluster.org/pub/gluster/glusterfs/LATEST/pub.key`, import the key using rpm and the syntax given below:

```
# rpm --import https://download.gluster.org/pub/gluster/glusterfs/LATEST/rsa.pub

Within twenty-four hours of authoring the above, I saw oVirt maintainers post an update indicating they fixed the key location. I have not tested, so will leave the above until verified.
```
***

###oVirt Engine Appliance Package

```
# yum install -y ovirt-engine-appliance
```

Results with
```
===================================================================================================================
 Package                          Arch             Version                               Repository           Size
===================================================================================================================
Installing:
 ovirt-engine-appliance           noarch           3.6-20160301.1.el7.centos             ovirt-3.6           987 M

Transaction Summary
===================================================================================================================
Install  1 Package

Total download size: 987 M
Installed size: 1.0 G
Is this ok [y/d/N]:
```

###oVirt Deploy

Time to deploy oVirt on the first Compute host. I would advise using either screen or tmux. I prefer tmux and it is installed using 'yum install tmux'.

```
# tmux new-session -s ovirtdeploy
# hosted-engine --deploy
```

***
**Error!**

If you recieve `[ ERROR ] Failed to execute stage 'Programs detection': hosted-engine cannot be deployed while NetworkManager is running, please stop and disable it before proceeding` during the deployment, please review the prior article in the series <i>Compute Host Build with Centos 7 1511</i> and review section titled <i>Network Manager</i>.
***

###References

* http://www.ovirt.org/Architecture
* http://www.ovirt.org/Quick_Start_Guide
* http://www.ovirt.org/Features/Self_Hosted_Engine
* http://www.ovirt.org/Hosted_Engine_Console
* http://community.redhat.com/blog/2014/10/up-and-running-with-ovirt-3-5/
* http://community.redhat.com/blog/2014/11/up-and-running-with-ovirt-3-5-part-two/

##Next
Next article in the series is [x](x). 
