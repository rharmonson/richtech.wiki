# OSVDC Series: Misc Notes

## Increase disk size (by 10 Gb)

```
# qemu-img resize <name>.qcow2 +10G
```

## Fedora & Predictable Network Names

During installation, select <tab> and append kernel parameters net.ifnames and biosdevname.

```
vmlinuz .. net.ifnames=0 biosdevname=0
```

## SSH & Keys

1. Use `ssh-keygen` to generate rsa (default) key pair in ~/.ssh for userX.

1. Use `ssh-copy-id userX@hostname` to copy userX public (default) key to the host's ~/.ssh/authorized_keys for userX. Note: completing this step prior to disabling SSH password simplifies the process.

1. Use `ssh-keyscan hostname` to retrieve pubic keys of a host to ~/.ssh/known_hosts

## Time

If local time is off, so will UTC and RTC. At this time, chrony is problematic, so

```
# dnf remove chrony
# dnf install ntpd
# vi /etc/ntp.conf
```

Also

```
# timedatectl set-ntp off
# timedatectl set-time "2016-09-11 06:20:00"
# timedatectl set-ntp on
# reboot
```

## SS 4 Nutters

```
ss -4nutas
```

## iptables -m multiport

```
iptables -I INPUT -p udp -m multiport --dports 88,464,53,123 -j ACCEPT
iptables -I INPUT -p tcp -m multiport --dports 80,443,389,636,88,464,53 -j ACCEPT
```

## FreeIPA Client Installation

***

KDM does not appear to support IPA, however, GDM does. Not a fan of Gnome 3, so..

***

### Disable chronyd

```
# systemctl stop chronyd
# systemctl disable chronyd
# systemctl mask chronyd
```

### Name Resolution

If assigning DNS via DHCP to use FreeIPA hosts, name resolution is ready. Otherwise, you will need to configure the client host to use FreeIPA hosts.

1. Update /etc/NetworkManager/NetworkManager.conf to have "DNS=none" under the "[MAIN]" section.
1. `systemctl restart NetworkManager`
1. `rm /etc/resolv.conf` (?unnecessary?) 
1. `echo "search mydomain.net" > /etc/resolv.conf`
1. `echo "nameserver 192.168.10.1" >> /etc/resolv.conf`
1. `echo "nameserver 192.168.10.2" >> /etc/resolv.conf`

### Install IPA Client

```
# ipa-client-install --force-ntpd --enable-dns-updates --mkhomedir
```

## FreeIPA Replication

```
# ipa-replica-manage list -v $HOSTNAME
```

log: (/var/log/dirsrv/slapd-YOUR-REALM/errors

```
# ipa-replica-manage re-initialize --from [FQDN]
```

## Certificates

Reference:

https://github.com/oVirt/ovirt-engine-extension-aaa-ldap

>The root certificate should be obtained from the LDAP server, exact
>method is vendor specific.
>
>**OpenLDAP**
>
>    Open /etc/openldap/slapd.conf
>    Seek TLSCACertificateFile or TLSCACertificatePath.
>    Locate certificate file.
>
>**FreeIPA**
>
>    /etc/ipa/ca.crt
>
>**Active Directory**
>
>    Windows: > certutil -ca.cert myrootca.der
>    Linux:   $ openssl -in myrootca.der -inform DER -out myrootca.pem
>
>**Most LDAP servers** will provide root certificate within TLS/SSL negotiation.
>Use the following sequence to extract:
>
>    $ openssl s_client -connect @HOST@:636 -showcerts < /dev/null
>
>    Copy/paste the last certificate into myrootca.pem
>    Copy/paste the first certificate into end.pem
>
>Check if it is a root certificate:
>
>$ openssl verify -CAfile myrootca.pem end.pem

## KVM & Nested VT-d Guests

Enabled?

```
cat /sys/module/kvm_intel/parameters/nested
N
```

If not edit `/boot/efi/EFI/fedora/grub.cfg`

and add

`kvm-intel.nested=1`

reboot and check

```
cat /sys/module/kvm_intel/parameters/nested
Y
```

Using virtmanager, edit guest cpu and TYPE "host-passthrough"

execute "virt-host-validate" (after ovirt-guest-agent-common?) = pass for all checks.

alternative, use vmWares CPUID utility from waaay-back

http://download3.vmware.com/software/vi/VMware-CPU-Compatibility-e.x.p-160658.zip

## Import OVA Using engine-image-uploader

Reference: http://www.ovirt.org/develop/developer-guide/engine/engine-tools/

1. Copy oVirt OVA to oVirt Engine host `/tmp/filename.ova`
1. Execute `engine-image-uploader -e exportdom --name=ManageIQ upload /tmp/manageiq-ovirt-darga-4.1.ova`
1. Connect to oVirt Administrator portal
1. From "System" select the Export Domain; exportdom
1. Select "Template Import" tab
1. Select "Import" then "OK"
1. Specify a name then "OK"
1. Monitor the template import task until complete.
1. Done
Note that the OVA import may (will?) fail if not an oVirt OVA. Using virt-v2v is an option.

## Misc Packages

`# yum install yum-utils deltarpm tmux bind-utils iptables-services`

## SELinux 1-liner

`sed -i 's/=enforcing/=permissive/g' /etc/selinux/config`

## UID/GID

Add user with specified UID and auto-create with GID of the same value.
```
# useradd -u 2000 userx
```

Modify existing user with new UID / GID. User home updates with the correct UID but not GID. Research!
```
# usermod -u 2000 userx
# groupmod -g 2000 userx
```

## virtual Disk Management on oVirt 4 and CentOS 7

https://github.com/rharmonson/richtech/wiki/OSVDC-Series:--Virtual-Disk-Management-on-oVirt-4-and-CentOS-7

## SELinux & SED

```
sed -i 's/=enforcing/=permissive/g' /etc/selinux/config
```

## Backup USB Flash Drive

Identify the device

```
lsblk
```

Create image for device sdc with one or more partitions.

```
sudo dd if=/dev/sdc of=/path/to/file.img bs=4M status=progress
```

Review the results

```
ls -i ~/*.img
```

## Fedora Media Writer

```
sudo dnf install mediawriter
```

## Create User directroy after useradd

```
cp -ar /etc/skel/ /home/$user && chown -R $user:$user /home/$user 
```

## yum and excludes

Edit /etc/yum.conf to exclude packages.

```
exclude=kernel*
```

Update and ignore excludes.

```
yum --disableexcludes=all update
```

## dd with progress

```
sudo dd if=CentOS-7-x86_64-DVD-1908.iso of=/dev/sdc status=progress
```

## Create terminal transcript

```
script ~/file.log
```

## Module Reset

During `dnf system-upgrade reboot` you may receive an error and abort.

Error:

```
terminate called after throwing an instance of 'libdnf::ModulePackageContainer::EnableMultipleStreamsException'
  what():  Cannot enable multiple streams for module 'gimp'
Aborted (core dumped)
```

Fix:

```
dnf module reset gimp
```

## Search files for string and print filename

`grep -l [searchstring] [path/file]`

for `file` wildcards can be used to search files in a directory and `-r` supports recursive greps.

`grep -rl test/*.json`.

If you want to display the matching line as well as the file, use `-H` instead of `-l`.

`grep -Hr test`

## Remove duplicate lines

The following one-liner will delete all duplicate lines in a file but not `!NF` blank lines.

`gawk -i inplace '!NF || !a[$0]++' /path/to/file`

## Generate certificate and signing request with subjectAltName

```
openssl req -new -nodes -sha256 -out myserver.csr -newkey rsa:2048 -keyout myserver.key -extensions v3_req -subj "/C=US/ST=myState/L=myCity/O=myCompany/OU=IT/CN=myserver.domain.dom" -reqexts SAN -config <(cat /etc/pki/tls/openssl.cnf <(printf "[SAN]\nsubjectAltName=DNS:myserver.domain.dom,DNS:altmyserver.domain.dom,IP:###.###.###.###"))
```