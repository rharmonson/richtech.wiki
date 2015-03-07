# (DRAFT)Vyos Firewall

Vyos is a open source router, firewall, and VPN operating system based on Debian. You can find additional information and downloads at `vyos.net`.

This article's context is the use of Vyos as a virtual firewall. I will be utilizing VMware Workstation 11, but the information should apply to ESXi, Hyper-v, KVM, etc. I will be using Vyos Helium, 1.1.3. 64 bit ISO.

## Virtual Machine Creation
After download of the installation ISO, create a new virtual machine specifying the following:
* Linux BSD 6 64 bit
* 1 CPU
* 512 MB RAM
* NAT or Bridge NIC
* 2 GB, LSI Logic, SCSI Disk

Note: Creating a 'New Virtual Machine' in VMware Workstation 11 using 'Typical' will use the specifications above with the exception you will need to specify 2 GB versus 20 GB disk size. Also, when using VMware Workstation and selecting an initial network interface card, I would advise either select NAT or Bridged. I prefer Bridged if I expect to be connecting outside of the lab. If using a hypervisor, eg. ESXi, the decision is unnecessary.

Due to the very small disk size, I preallocate, but it is not required. In addition, customize hardware and remove the following:
* USB Controller
* Sound Card
* Printer

If you did not mount the Vyos installation media during the creation of the virtual machine, do so before moving to the next step.

Next, power-on to firmware or BIOS and disable all unneeded devices. With VMware Workstation I disable Legacy Floppy A, then under 'Advanced' and 'I/O Device Configuration' disable all items:
* Serial ports
* Parallel port
* Floppy controller

Exit saving changes. After the power cycle, Vyos should load and execute from the ISO to complete with a login prompt "Welcome to Vyos - vyos tty1, vyos login:."

Note you may see an error being generated to the console "INIT: Id "TO" respawning too fast: disabled for 5 minutes." This can be safely ignored and we will correct below. Hit [enter] if the message is displayed to login using user name `vyos` and password `vyos`.

## Vyos Install
After login using user `vyos` and password `vyos` we need to install Vyos to our virtual machine's disk.
```
$ install image
```

Accept the defaults until prompted with `This will destroy all data on /dev/sda. Continue? (Yes/No) [No]:` and respond with `y`

Continue the installation accepting the defaults and provide a new password for user 'vyos.'

Installation completes with `Done!` then execute `reboot` and respond with `y` to reboot.

At this point, you may unmount the installation media.

## Vyos Configuration

Login as Vyos and enter configuration mode
```
$ configure
[Edit]
#
```

You will see two indicators that you are in configuration mode. The most obvious is `[Edit]` and the second is the prompt has changed from `$` to `#`. Like previous network operating systems, command syntax is contextual and does not require typing the complete command for generally the first three character will suffice. In addition, hit [tab] for auto-completion or a display of available commands fitting your current context and typed text. Lastly, to exit configure mode use the `exit` command.

### Disable TTyS0 (serial) Console

Before moving forward, let's get rid of the annoying "INIT: Id "TO" respawning too fast: disabled for 5 minutes." message on the console by disable TTyS0 then rebooting. Why would you want TTyS0? If you were installing Vyos on hardware without a VGA display, a serial communication port would be required to install and configure prior to having access via SSH.

```
[Edit]
# delete system console device ttyS0
# commit
# save
# exit
$ reboot

```

### Set Host Name
Configure firewall host name.
```
[Edit]
# set system host-name myfw.mydomain.net
# show system host-name
>host-name myfw.mydomain.net
# commit
# save
```
### Set Name Server
Configure DNS for the firewall. Execute the command for each DNS host. This command is additive.
```
[Edit]
# set system name-server 8.8.8.8
# show system name-server
+name-server 8.8.8.8
# commit
# save
```

### Set Interface to DHCP
```
[Edit]
# set interfaces ethernet eth0 address dhcp
# set interfaces ethernet eth0 description 'OUTSIDE'
# show interfaces ethernet eth0
+address dhcp
+description OUTSIDE
 duplex auto
 hw-id ##:##:##:##:##:##
 smp_affinity auto
 speed auto
# commit
[ interfaces ethernet eth0 address dhcp ]
Starting DHCP client on eth0 ...
# save
# ip addr
```

The last command `ip addr` should result with eth0 having an inet address provided by DHCP. If not, backup and review the instructions or verify you virtual machine network interface settings.

### Set Service SSH
To effectively manage the firewall, it is time to enable SSH. Besides, you may not have had copy and past functionality up to this point. SSH will simplify moving forward with this tutorial.
```
[Edit]
# set service ssh
# show service
+ssh {
+}
# commit
[ service ssh ]
Restarting OpenBSD Secure Shell server: ssh.
# save
```

If you didn't note eth0's IP address, execute `ip addr` and jot down its inet (IP) address. Open you favorite SSH client, specify the IP address, and provide the credentials to login. When done, `exit` to close the SSH session.

If you are new to SSH, I would advise the venerable PuTTY for Windows users. In Linux, just use the built-in client. PuTTY and its checksums can be found at the authors website given below. I would not advise downloading from other sources.
```
http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
```

###Set Interfaces

Our network topology will consist of four networks

| Desc | IP Addr | int | vmnet |
| OUTSIDE | DHCP | eth0 | vmnet |
| DMZ | 172.19.201.0/24 | eth1 | vmnet |
| INTRANET | 172.19.202.0/24 | eth2 | vmnet |
| ACCESS | 172.19.203.0/24 | eth3 | vmnet |

=============================
below this point is garbage. it will be deleted on completion of the article.
*****************************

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