# [DRAFT]Ansible Notes
This post is just notes to be placed in a larger article at a later time. If it is MIA, search wiki for "ansible" to locate the resulting article.

## Ansible Host

I use a CentOS 7 Gnome Workstation virtual machine for administrator tasks including Ansible. 

### Create User

```
useradd ansuser
passwd ansuser
```

### Create Keys
Either su or logon on as the new user.
```
ssh-keygen
```

Backup the keys to a safe location.


## Managed Host
Connect to the host to be managed by Ansible.

### Create User

```
useradd ansuser
passwd ansuser
```

### Copy Key
From the Ansible host, using ssh-copy-id to create or update ~/.ssh/authorized with the public key on the host to be managed by Ansible.

```
ssh-copy-id 192.168.1.2
```

## Edit sshd_config
Return to the managed host to update sshd_config.

```
vi /etc/ssh/sshd_config
```

Update the following values, but update PasswordAuthentication to permit or deny authentication as desired. Setting all items below with a value of no, password authentication will not be permitted.

```
PermitRootLogin no
PasswordAuthentication no
ChallengeResponseAuthentication no
GSSAPAuthentication no
```

Note the values below are the defaults so no action need be taken.

```
#Protocol 2
#RSAAuthentication yes
#PubkeyAuthentication yes
```

## Adding Managed Hosts

```
ssh-keyscan server1.example.com >> ~/.ssh/known_hosts
```

```
for i in $(cat hostnames.txt)
do
ssh-keyscan $i >> ~/.ssh/known_hosts
done
```

## SUDO

```
su visudo
```

Find root and a new line with
```
ansuser ALL=(ALL)	NOPASSWD: ALL
```

Disable requiretty and enable visiblepw to permit ansible pipelines in CentOS 7 or earlier. Disabled by default in Fedora.

```
su visudo
```

Update the requiretty entry to either

```
Defaults	!requiretty
..
Defaults	visiblepw
```

or

```
Defaults:ansuser !requiretty
..
Defaults:ansuser visiblepw
```

***

**Warning!**

When using ssh-copy-id, it will create .ssh and authorized_hosts. The resulting directory and file will have the *correct* permissions. If you create them yourself using mkdir and touch, the permissions will permit read and, apparently, sshd checks. The result is the ominous and confusing 'authentication failure.' Correct permissions are:

* .ssh = 700
* authorized_hosts = 600

***

## Done!?
