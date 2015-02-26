# (DRAFT)Vyos Firewall & Basic Configurations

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

##DHCP Service
(DRAFT)
#we start the pool at 100 and stop at 199, but you can use more, like 50-250 or whatever.
set service dhcp-server shared-network-name ETH1_POOL subnet 172.16.0.0/24 start 172.16.0.100 stop 172.16.0.199
set service dhcp-server shared-network-name ETH1_POOL subnet 172.16.0.0/24 default-router 172.16.0.1
#if you want to cache DNS and provide it from the router, use the next 2 lines
set service dhcp-server shared-network-name ETH1_POOL subnet 172.16.0.0/24 dns-server 172.16.0.1
set service dns forwarding listen-on eth1
#if you dont want to cache DNS and provide it from the router, use the following 2 lines instead
#uses Google DNS, but you could specify any DNS servers here, or internal ones even
set service dhcp-server shared-network-name ETH1_POOL subnet 172.16.0.0/24 dns-server 8.8.8.8
set service dhcp-server shared-network-name ETH1_POOL subnet 172.16.0.0/24 dns-server 8.8.4.4
set service dhcp-server shared-network-name ETH1_POOL authoritative enable
commit

dhcp-server gateway
set service dhcp-server shared-network-name <NAME-OF-NETWORK> subnet <SUBNET-ADDR/MASK> default-router <IP-ADDRESS>

http://www.rackspace.com/knowledge_center/article/configuring-interface-based-firewall-on-the-vyatta-network-appliance