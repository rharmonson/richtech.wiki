#[DRAFT]Virtualization Services with oVirt 3.6 and oVirt Engine Appliance

Revised: March 24, 2016

Article 8 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

***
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

Time to deploy oVirt and oVirt Engine Appliance on the first Compute host. The minimum requirements are 2 CPU cores and 4 GB RAM and recommended requirements are 4 CPU cores and 16 GB RAM as described at http://wiki.ovirt.org/documentation/quickstart/quickstart-guide/. Initial attempts using the minimum requirements were painful, so as a compromise, I will be using 4 CPU cores and 8 GB RAM.

If using SSH and not using `screen` or `tmux` the deployment will complain and advise to use screen. I prefer tmux and it can be installed using `yum install tmux`.

```
tmux new-session -s ovdeploy
# hosted-engine --deploy
```

***
**Error!**

If you receive `[ ERROR ] Failed to execute stage 'Programs detection': hosted-engine cannot be deployed while NetworkManager is running, please stop and disable it before proceeding` during the deployment, please review the prior article in the series <i>Compute Host Build with Centos 7 1511</i> and section titled <i>Network Manager</i>.
***

##oVirt Removal

references:

* https://www.ovirt.org/documentation/how-to/hosted-engine/
* http://lists.ovirt.org/pipermail/users/2014-May/024423.html

In the process of designing the cluster and authoring this document, it was invaluable to be able to remove oVirt and take, yet, another run at the installation. Depending on how far you get into the installation, resuming the deployment may not be plausible. Below is an example of a cleanup process with the assumption that the oVirt Engine Appliance was deployed.

```
# hosted-engine --set-maintenance --mode=global
# hosted-engine --vm-poweroff
```

Copy the bash script below then `vi ovirtcleanup.sh` and paste.

```
#!/bin/bash

echo "stopping services"
service vdsmd stop 2>/dev/null
service supervdsmd stop 2>/dev/null
initctl stop libvirtd 2>/dev/null

echo "removing packages"
yum remove \*ovirt\* \*vdsm\* \*libvirt\*

rm -fR /etc/*ovirt* /etc/*vdsm* /etc/*libvirt* /etc/pki/vdsm

FILES=" /etc/init/libvirtd.conf"
FILES+=" /etc/libvirt/nwfilter/vdsm-no-mac-spoofing.xml"
FILES+=" /etc/ovirt-hosted-engine/answers.conf"
FILES+=" etc/vdsm/vdsm.conf"
FILES+=" etc/pki/vdsm/*/*.pem"
FILES+=" etc/pki/CA/cacert.pem"
FILES+=" etc/pki/libvirt/*.pem"
FILES+=" etc/pki/libvirt/private/*.pem"
for f in $FILES
do
   [ ! -e $f ] && echo "? $f already missing" && continue
   echo "- removing $f"
   rm -f $f && continue
   echo "! error removing $f"
   exit 1
done

DIRS="/etc/ovirt-hosted-engine /var/lib/libvirt/ /var/lib/vdsm/ /var/lib/ovirt-hosted-engine-* /var/log/ovirt-hosted-engine-setup/ /var/cache/libvirt/"
for d in $DIRS
do
   [ ! -d $f ] && echo "? $d already missing" && continue
   echo "- removing $d"
   rm -fR $d && continue
   echo "! error removing $d"
   exit 1
done
```

Set the file to be executable via `chmod 700 ovirtcleanup.sh` then `./ovirtcleanup.sh`. The result is the removal of packages and cleanup of local file system.
 
The last step is to clean up the NFS Data storage. In my case, I connect to FreeNAS via SSH and execute `rm -fr /mnt/r10vol/data/*`.

###References

* http://www.ovirt.org/Architecture
* http://www.ovirt.org/Quick_Start_Guide
* http://www.ovirt.org/Features/Self_Hosted_Engine
* http://www.ovirt.org/Hosted_Engine_Console
* http://community.redhat.com/blog/2014/10/up-and-running-with-ovirt-3-5/
* http://community.redhat.com/blog/2014/11/up-and-running-with-ovirt-3-5-part-two/

##Next
Next article in the series is [x](x). 
