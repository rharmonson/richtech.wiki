#Vyos Firewall & Basic Configurations

1. vyos
build vmx
boot from vyos iso
user: vyos, password: vyos
$ install image
unmount cdrom
$ reboot

init: id "to" respawning too fast: disabled for 5 minutes
We are not using a console, thus `delete system console device ttyS0`.


```
$ configure
$ delete system console device ttyS0
$ set system-host-name host.domain.net
$ set system name-server 8.8.8.8
$ set system name-server 8.8.4.4
$ set interfaces ethernet eth0 'dhcp'
$ set interfaces ethernet eth0 description 'Outside'
$ set interfaces ethernet eth1 address '192.168.101.1/24'
$ set interfaces ethernet eth1 description 'Inside' (or Mgmt)
$ set nat source rule 999 outbound-interface 'eth0'
$ set nat source rule 999 source address '192.168.101.0/24'
$ set nat source rule 999 translation address masquerade
$ set service ssh
$ set service dns forwarding cache-size '0'
$ set service dns forwarding listen-on 'eth1'
$ set service dns forwarding name-server '8.8.8.8'
$ set service dns forwarding name-server '8.8.4.4'
$ commit
$ save
$ exit

```