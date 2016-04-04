#[DRAFT]Virtualization Services with oVirt 3.6 and oVirt Engine Appliance

Revised: April 3, 2016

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
[root@node1 ~]#  yum install -y http://resources.ovirt.org/pub/yum-repo/ovirt-release36.rpm
Loaded plugins: fastestmirror
ovirt-release36.rpm                                      | 9.5 kB     00:00
Examining /var/tmp/yum-root-zlR68p/ovirt-release36.rpm: ovirt-release36-007-1.noarch
Marking /var/tmp/yum-root-zlR68p/ovirt-release36.rpm to be installed
Resolving Dependencies
--> Running transaction check
---> Package ovirt-release36.noarch 0:007-1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package               Arch         Version        Repository              Size
================================================================================
Installing:
 ovirt-release36       noarch       007-1          /ovirt-release36       8.1 k

Transaction Summary
================================================================================
Install  1 Package

Total size: 8.1 k
Installed size: 8.1 k
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : ovirt-release36-007-1.noarch                                 1/1
  Verifying  : ovirt-release36-007-1.noarch                                 1/1

Installed:
  ovirt-release36.noarch 0:007-1

Complete!
```

###Hosted Engine & Appliance

Install the hosted engine package.

```
# yum install -y ovirt-hosted-engine-setup ovirt-engine-appliance
```

Results with

```
x
```

###oVirt Deploy

Time to deploy oVirt and oVirt Engine Appliance on the first Compute host. The minimum requirements are 2 CPU cores and 4 GB RAM and recommended requirements are 4 CPU cores and 16 GB RAM as described at http://wiki.ovirt.org/documentation/quickstart/quickstart-guide/. I will be using 4 CPU cores and 8 GB RAM.

If using SSH and not using `screen` or `tmux` the deployment will complain and advise to use screen. I prefer tmux and it can be installed using `yum install tmux`.

```
# tmux
# hosted-engine --deploy
```

***
**ERROR**

If you receive an error than NetworkManager is running. You failed to stop and disable NetworkManager as described in the prior article in the series.

```
# systemctl stop NetworkManager
# systemctl mask NetworkManager
```
***

##INSERT STUFF HERE

Hang in there folks! I am assembling the second Compute host then I will wipe and rebuild everything to check documentation. As things progress, I will revise and make corrections to the design and implementation documents (these articles). Give me a week or so.. My estimates are typical off and need to be multiplied by 200 to 300 percent. Hopefully, not!

![ovirtmanager](https://cloud.githubusercontent.com/assets/7966126/14038470/6a99d00c-f20e-11e5-86a0-ecf250792237.jpg)

##NFS Testing

If you ran into problems with storage during the initial deploy, test your storage connectivity. oVirt's website provides a brief and excellent guide found here:

* http://www.ovirt.org/documentation/how-to/troubleshooting/troubleshooting-nfs-storage-issues/

The basic process is to su to user vdsm, mount the NFS export, then create a file to verify access and ownership. The deploy script creates user vdsm and group kvm with uid and gid of 36.

```
[root@node1 ~]# mkdir /tmp/tmpmnt
[root@node1 ~]# su - vdsm -s /bin/bash
Last login: Tue Mar 22 23:36:03 PDT 2016 on pts/2
-bash-4.2$ sudo -n /bin/mount -t nfs -o soft,nosharecache,timeo=600,retrans=6,nfsvers=4 192.168.101.10:/mnt/r10vol/data /tmp/tmpmnt
-bash-4.2$ touch /tmp/tmpmnt/test
-bash-4.2$ ll /tmp/tmpmnt/test
-rw-r--r--. 1 vdsm kvm 0 Mar 22 21:47 /tmp/tmpmnt/test
-bash-4.2$ rm /tmp/tmpmnt/test
-bash-4.2$ exit
[root@node1 ~]# rmdir /tmp/tmpmnt
```

##oVirt Removal

references:

* https://www.ovirt.org/documentation/how-to/hosted-engine/
* http://lists.ovirt.org/pipermail/users/2014-May/024423.html

In the process of designing the cluster and authoring this document, it was invaluable to be able to remove oVirt and take, yet, another run at the installation. Depending on how far you get into the installation, resuming the deployment may not be plausible. Below is an example of the cleanup process.

```
# hosted-engine --set-maintenance --mode=global
# hosted-engine --vm-poweroff
```

Copy the bash script below then `vi ovirtcleanup.sh`, insert, and paste.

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
