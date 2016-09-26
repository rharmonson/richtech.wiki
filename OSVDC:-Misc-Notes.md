#OSVDC Series: Misc Notes

##Increase disk size (by 10 Gb)

```
# qemu-img resize <name>.qcow2 +10G
```

##Fedora & Predictable Network Names

During installation, select <tab> and append kernel parameters net.ifnames and biosdevname.

```
vmlinuz .. net.ifnames=0 biosdevname=0
```

##SSH & Keys

1. Use `ssh-keygen` to generate rsa (default) key pair in ~/.ssh for userX.

1. Use `ssh-copy-id userX@hostname` to copy userX public (default) key to the host's ~/.ssh/authorized_keys for userX. Note: completing this step prior to disabling SSH password simplifies the process.

1. Use `ssh-keyscan hostname` to retrieve pubic keys of a host to ~/.ssh/known_hosts

##Time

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

##SS 4 Nutters

```
ss -4nutas
```

##iptables -m multiport

```
iptables -I INPUT -p udp -m multiport --dports 88,464,53,123 -j ACCEPT
iptables -I INPUT -p tcp -m multiport --dports 80,443,389,636,88,464,53 -j ACCEPT
```

##FreeIPA Client Installation

###Disable chronyd

```
# systemctl stop chronyd
# systemctl disable chronyd
# systemctl mask chronyd
```

###Name Resolution

If assigning DNS via DHCP to use FreeIPA hosts, name resolution is ready. Otherwise, you will need to configure the client host to use FreeIPA hosts.

1. Update /etc/NetworkManager/NetworkManager.conf to have "DNS=none" under the "[MAIN]" section.
1. `systemctl restart NetworkManager`
1. `rm /etc/resolv.conf` (?unnecessary?) 
1. `echo "search mydomain.net" > /etc/resolv.conf`
1. `echo "nameserver 192.168.10.1" >> /etc/resolv.conf`
1. `echo "nameserver 192.168.10.2" >> /etc/resolv.conf`

###Install IPA Client

```
# ipa-client-install --force-ntpd --enable-dns-updates
```