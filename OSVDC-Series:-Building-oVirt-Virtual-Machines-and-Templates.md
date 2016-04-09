#Building oVirt Virtual Machines and Templates
Revised: April 9, 2016

Article 11 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##ISO Images

oVirt's <i>Quick Start Guide</i> provides guidance on `engine-iso-uploader.` If using the oVirt Manager appliance, I would advise using the `ovirt-iso-uploader` from a Compute host.

Reference: `http://www.ovirt.org/documentation/quickstart/quickstart-guide/`

Connect to either node1 or node2, then install `ovirt-iso-uploader`.

```
[root@node1 ~]# yum install ovirt-iso-uploader
```

Results with

````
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

If you have ISO media available via NFS, mount the export. Otherwise, obtain the media using `curl`. Many web sites use redirects, so use the `-L` option to permit redirects. The `-O` uses the remote file name or you can use `-o` to specify a different file name as the output.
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

##more to come..

##Next
Next article in the series is [x](x).