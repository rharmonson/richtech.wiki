# OSVDC: Building oVirt Virtual Machines and Templates

***

Revised: October 15, 2017; added details on virtio-win & guest tools

Revised: September 7, 2016; added references to CentOS 7.2.1511 build and template articles

Revised: June 25, 2016; added `scp` example

***

Article 11 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

The purpose of this guide is to provide the basics of building your first virtual machine using oVirt.

## ISO Images

oVirt's <i>Quick Start Guide</i> provides guidance on `engine-iso-uploader.` If using the oVirt Manager appliance, I would advise using the `ovirt-iso-uploader` from a Compute host.

Reference: `http://www.ovirt.org/documentation/quickstart/quickstart-guide/`

Connect to either node1 or node2, then install `ovirt-iso-uploader`.

```
[root@node1 ~]# yum install ovirt-iso-uploader
```

Results with

```
================================================================================
 Package                Arch       Version                  Repository     Size
================================================================================
Installing:
 ovirt-iso-uploader     noarch     3.6.0-1.el7.centos       ovirt-3.6      37 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 37 k
Installed size: 110 k
Is this ok [y/d/N]:
```

Edit `isouploader.conf` to reflect your environment to simplify use of ovirt-iso-uploader or specify at execution. Use `ovirt-iso-uploader -h` for details on the options and format. As an example, my isouploader.conf is given below.

```
[root@node1 ~]# cat /etc/ovirt-engine/isouploader.conf

[ISOUploader]
#
###  oVirt Engine Configuration:
#
## username to use with the REST API
user=admin@internal
# the oVirt Engine REST API password.
#passwd=
## hostname or IP address of the oVirt Engine
engine=192.168.101.21:443
## CA certificate used to validate the engine.
#cert-file=/etc/pki/ovirt-engine/ca.pem

#
###  ISO Storage Domain Configuration
## the ISO domain to which the file(s) should be uploaded
iso-domain=isodom
## the NFS server to which the file(s) should be uploaded.
##nfs-server=example.com:/path/to/some/dir
##

#
###  SSH Configuration
## the SSH user that the program will use for SSH file transfers.
#ssh-user=USER
## the port to ssh and scp on
#ssh-port=22
## the identity file (private key) to be used for accessing the file server.
#key-file=KEYFILE
```

Test by executing ovirt-iso-uploader. Note the --insecure is to ovoid `[ERROR]::oVirt API connection failure` due to the self-signed SSL certificate.

```
[root@node1 tmp]# ovirt-iso-uploader --insecure list
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort):
ISO Storage Domain Name   | Datacenter                | ISO Domain Status
isodom                    | Default                   | active
```

If you have ISO media available via NFS, mount the export or use `scp`. Generally, I `cd` to `/tmp` and copy using the syntax below.

```
scp root@[IP Address or Host Name]:/path/to/file.iso .
```

Otherwise, obtain the media using `curl`. Many web sites use redirects, so use the `-L` option to permit redirects. The `-O` uses the remote file name or you can use `-o` to specify a different file name as the output.

```
[root@node1 ~]# cd /tmp
[root@node1 tmp]# curl -L -O https://download.fedoraproject.org/pub/fedora/linux/releases/23/Workstation/x86_64/iso/Fedora-Live-Workstation-x86_64-23-10.iso
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100 1401M  100 1401M    0     0  2781k      0  0:08:35  0:08:35 --:--:-- 2787k
[root@node1 tmp]#
```

Upload the Fedora ISO image.

```
[root@node1 tmp]# ovirt-iso-uploader --insecure upload Fedora-Live-Workstation-x86_64-23-10.iso
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort):
Uploading, please wait...
INFO: Start uploading Fedora-Live-Workstation-x86_64-23-10.iso
Uploading: [########################################] 100%
INFO: Fedora-Live-Workstation-x86_64-23-10.iso uploaded successfully
[root@node1 tmp]#
```

Reviewing the changes in oVirt, select "Storage," the ISO domain "isodom," then in the details pane select "Images." The Fedora ISO image should be displayed.

![isodom images](https://cloud.githubusercontent.com/assets/7966126/14402346/c7539352-fde7-11e5-8242-4d16d9b52b6f.jpg)

***

**Note**

You could mount the NFS export for the ISO Storage domain using an administrator workstation and copy ISO images. However, you will need to `chown vdsm:kvm` and `chmod 640` the files. The directory path will look something like the example given below. Right now, my thought is I will be using the ovirt-iso-uploader for new ISO images, but for my existing repository of ISO images, it is simpler to copy the entire contents, chown, then chmod.

Example to oVirt's ISO Storage Domain Path

```
/mnt/r10vol/iso/14f43d67-883d-424d-b194-dbbf3abbaaaa/images/11111111-1111-1111-1111-111111111111/<file.iso>
```

***

## Virtual Machine

### Create

Creating a Fedora 23 Workstation, I used the following settings:

1. Connect to oVirt and authenticate to the Administration Portal
1. Select "Virtual Machines" tab
1. Select "New VM" button
1. Cluster "Default" or you data center (default)
1. Template: Blank (default)
1. Operating System: Red Hat Enterprise Linux 7.x x64
1. Instance Type: Custom (default)
1. Optimize for: Desktop (default)
1. Name: wsadmin
1. VM Id: 
1. Description: Fedora 23
1. Comment: Administrator workstation
1. Select "Create" for Instance Images
1. Size(GB): 30
1. Select "OK" to accept the defaults for remaining items
1. nic1: vm101/infra101
1. Note "Console" on the side-bar but accept the default of 1 monitor
1. Select "Show Advanced Options"
1. Select "System" on the side-bar
1. Memory: 2048
1. Total Virtual CPUs: 2
1. Time Zone: <your time zone>
1. Select "Boot Options" from the side-bar
1. Second Device: CD-ROM
1. Check-mark "Attach CD"
1. Select Fedora-Live-Workstation-x86_64-23-10.iso
1. Select "OK"

## Install OS

1. Select and right-mouse click "wsadmin" virtual machine then select "Run"
1. Right-mouse click and select "Console"
1. Once connected to wsadmin, complete the Fedora installation.

***

**Note**

Due to the absence of DNS on the cluster, the "console.vv" file that is used to provide the console connection parameters will not work without editing. Simply replace the Compute host's host name with its IP address then launch.

If using Windows as a client, I would advise download the "VirtView" installer from https://www.virt-manager.org/download/.

***

## Templates

### CentOS

Complete a base build as described here:

* https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-x86_64-Base-Installation-Guide

Complete the sealing process and convert to template:

* https://github.com/rharmonson/richtech/wiki/CentOS-7-1511-Minimal-oVirt-Template

### Microsoft Windows

Building Windows differ in that you must supply drivers at installation time. This is how I do it.

Connect to the oVirt Engine via SSH, then

```
# yum install virtio-win
# engine-iso-uploader --iso-domain=[YourISODomain] upload /usr/share/virtio-win/virtio-win_amd64.vfd
```

Create your virtual machine, then select "Run Once" using the virtio-win_am64.vfd floppy and Windows installation DVD ROM. This will provide all the necessary drivers to complete the installation.

Once the installation is complete, reboot, then install the oVirt Guest Tools.

```
# yum install ovirt-guest-tools-iso
# engine-iso-uploader --iso-domain=[YourISODomain] upload /usr/share/ovirt-guest-tools-iso/ovirt-tools-setup.iso
```

The oVirt Guest Tools, also, contains additional virtio-win drivers. The primary symptom of not having the Guest Tools installed is mouse pointer not being correctly grabbed and released.

## Anything Else?

At this point, I would advise building one or two DNS hosts that can resolve Compute and Storage hosts and the oVirt Manager. It will simplify management of the cluster and services provided by your future virtual machines. Once built, I would continue to use /etc/hosts for resolving cluster hosts and the appliance, but update our use of 8.8.8.8 to the new DNS virtual machine's IP address.

## Next
Next article in the series is [oVirt 3.6 Cluster Upgrade](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-oVirt-3.6-Cluster-Upgrade). 