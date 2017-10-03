# Virtualbox on Centos Notes

## Virtual Machines

### Install Dependencies

```
# yum install epel-release
# yum clean all
# yum update -y
# yum install -y dkms kernel-devel bzip2
```

### Install VirtualBox Additions

Within VirtualBox select "Devices" menu then "Insert Guest Additions CD Image..."

```
# mkdir /media/cdrom
# mount /dev/sr0 /media/cdrom
# cd /media/cdrom
# ./VBoxLinuxAdditions.run
```