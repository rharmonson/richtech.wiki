#(DRAFT) CentOS 6.6 & FreeRadius 2.1.12

***
**Update: May 15, 2015**
I have revised the build and completed using CentOS 7, SSSD and Freeradius 3 versus CentOS 6, PBIS and Freeraidus 2. Draft notes will be posted shortly. I will only post 7 1503 (aka 7.1) not 6.6 due to time and, well, it's redundant, besides the build with CentOS 7 is much cleaner and doesn't require third parties repos.

I should have it posted by May 21st.
***

***Update: April 24, 2015:*** It's alive! Alright, I have completed the build w/o security hardening. Frankly, I feel Power Broker Identity Service installation to be an information security eye-sore. With or without the hardening component, I will update this article in the next week. (fingerscrossed)

**Update: April 22, 2015:** I have picked this up, again. Hope to have a new article posted in the next couple weeks. Primary challenge at this point is FreeRADIUS configuration. I have all the other pieces working at this point.

**February 4, 2015:**
This article is dead. Frankly, I found the available documentation to be pretty bad, worse than usual, and decided it was a waste of my time. Keeping this document just in case I pick this project up in the future.**

**Richard**


##Overview
Proof of concept to use Freeradius to integrate Active Directory and Google Authenticator as a multifactor authentication solution for use with a VPN solutions supporting radius as an authentication realm.

##Architecture
Single host provides all services for integration with Active Directory domain "twofactor.net" and Google Authenticator. Identified components of aformentioned host as of November 10, 2014, are freeradius, samba, mysql, apache, php, mercurial, daloradius, ..

Active Directory Domain, Server 2008 R2: twofactor.net
Active Directly Directory Service or Domain Controller, Server 2008 R2: ds1 & ds2
FreeRadius, CentOS 6.5 host: rad1

##Package Installations
Below is the complete list of packages for installation.
```
# yum install freeradius freeradius-mysql freeradius-utils freeradius-krb5 freeradius-ldap mysql-server php php-mysql php-gd php-pear-DB samba mercurial
```

results:
```
================================================================================
 Package               Arch        Version                   Repository    Size
================================================================================
Installing:
 freeradius            x86_64      2.1.12-6.el6              base         1.4 M
 freeradius-krb5       x86_64      2.1.12-6.el6              base          47 k
 freeradius-ldap       x86_64      2.1.12-6.el6              base          62 k
 freeradius-mysql      x86_64      2.1.12-6.el6              base          56 k
 freeradius-utils      x86_64      2.1.12-6.el6              base         120 k
 mysql-server          x86_64      5.1.73-3.el6_5            base         8.6 M
 php                   x86_64      5.3.3-40.el6_6            updates      1.1 M
 php-gd                x86_64      5.3.3-40.el6_6            updates      109 k
 php-mysql             x86_64      5.3.3-40.el6_6            updates       84 k
 php-pear-DB           noarch      1.7.13-3.el6              epel         107 k
Installing for dependencies:
 apr                   x86_64      1.3.9-5.el6_2             base         123 k
 apr-util              x86_64      1.3.9-3.el6_0.1           base          87 k
 apr-util-ldap         x86_64      1.3.9-3.el6_0.1           base          15 k
 httpd                 x86_64      2.2.15-39.el6.centos      base         825 k
 httpd-tools           x86_64      2.2.15-39.el6.centos      base          75 k
 libXpm                x86_64      3.5.10-2.el6              base          51 k
 mysql                 x86_64      5.1.73-3.el6_5            base         894 k
 perl-DBD-MySQL        x86_64      4.013-3.el6               base         134 k
 php-cli               x86_64      5.3.3-40.el6_6            updates      2.2 M
 php-common            x86_64      5.3.3-40.el6_6            updates      527 k
 php-pdo               x86_64      5.3.3-40.el6_6            updates       78 k
 php-pear              noarch      1:1.9.4-4.el6             base         393 k

Transaction Summary
================================================================================
Install      22 Package(s)

Total download size: 17 M
Installed size: 53 M

...

Installed:
  freeradius.x86_64 0:2.1.12-6.el6       freeradius-krb5.x86_64 0:2.1.12-6.el6 
  freeradius-ldap.x86_64 0:2.1.12-6.el6  freeradius-mysql.x86_64 0:2.1.12-6.el6
  freeradius-utils.x86_64 0:2.1.12-6.el6 mysql-server.x86_64 0:5.1.73-3.el6_5  
  php.x86_64 0:5.3.3-40.el6_6            php-gd.x86_64 0:5.3.3-40.el6_6        
  php-mysql.x86_64 0:5.3.3-40.el6_6      php-pear-DB.noarch 0:1.7.13-3.el6     

Dependency Installed:
  apr.x86_64 0:1.3.9-5.el6_2                apr-util.x86_64 0:1.3.9-3.el6_0.1  
  apr-util-ldap.x86_64 0:1.3.9-3.el6_0.1    httpd.x86_64 0:2.2.15-39.el6.centos
  httpd-tools.x86_64 0:2.2.15-39.el6.centos libXpm.x86_64 0:3.5.10-2.el6       
  mysql.x86_64 0:5.1.73-3.el6_5             perl-DBD-MySQL.x86_64 0:4.013-3.el6
  php-cli.x86_64 0:5.3.3-40.el6_6           php-common.x86_64 0:5.3.3-40.el6_6 
  php-pdo.x86_64 0:5.3.3-40.el6_6           php-pear.noarch 1:1.9.4-4.el6      

Complete!

```
##Mercurial
Per FreeRadius HowTo, Setting up FreeRadius for the first time, we are going to install and utilize Mercurial for backup and recover of configuraiton changes to FreeRadius.

Installing Mercurial
```
# yum install mercurial
```

results:
```
================================================================================
 Package             Arch             Version              Repository      Size
================================================================================
Installing:
 mercurial           x86_64           1.4-3.el6            base           1.5 M

Transaction Summary
================================================================================
Install       1 Package(s)

Total download size: 1.5 M
Installed size: 7.0 M
Is this ok [y/N]: y
Downloading Packages:
mercurial-1.4-3.el6.x86_64.rpm                           | 1.5 MB     00:00     
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Installing : mercurial-1.4-3.el6.x86_64                                   1/1 
  Verifying  : mercurial-1.4-3.el6.x86_64                                   1/1 

Installed:
  mercurial.x86_64 0:1.4-3.el6                                                  

Complete!

```
Assign Mercurial `<user>`
```
# echo "[ui]" > ~/.hgrc
# echo "username = John Doe <john.doe@twofactor.net>" >> ~/.hgrc
```
Next, configure `/etc/raddb` for commitments.

```
# cd /etc/raddb
# hg init
# hg add
# hg commit

```

Enter a description of the commit then `wq`

To recover to a commit:
```
# hg revert

```

##FreeRadius & PAP
Validate basic FreeRadius operation using PAP using the instruction found here:
```
http://deployingradius.com/documents/configuration/pap.html
```

Enable and start radiusd service. This may be a good time to cleanup or revert as described above using Mercurial.
```
# chkconfig radiusd on
# service radiusd start

```

##MySQL Installation
Initial MySQL Setup

Enable MySQL Daemon
```
# chkconfig mysqld on
```

Start MySQL Daemon
```
# service mysqld start
```

Complete Initial MySQL Setup
```
# /usr/bin/mysql_secure_installation
```
Above: Answer appropriate to your installation, but, typically, respond "y" to each question.

##Samba Configuration for Authentication with Active Directory
Primary sources are from FreeRadius. It is incomplete!
```
http://deployingradius.com/documents/configuration/active_directory.html
http://wiki.freeradius.org/guide/FreeRADIUS-Active-Directory-Integration-HOWTO
http://confluence.diamond.ac.uk/display/PAAUTH/Using+Active+Directory+as+authentication+source
```

Samba is used for integration with Microsoft Active Directory. Advisable to use the same process for /etc/samba as completed for /etc/raddb utilizing mercurial. Follow the instructions, but `cd /etc/samba` versus `cd /etc/raddb`.

Update smb.conf
```
# vi /etc/samba/smb.conf
```

Under the "Global Settings" look for and begin by revising "workgroup"
```
        workgroup = TWOFACTOR
        server string = Samba Server Version %v
```

Next, scroll down to "Domain Members Options" revise to
```
        security = ADS
        realm = TWOFACTOR.NET
        password server = ds1.twofactor.net ds2.twofactor.net
```

##Kerberos Configuration
Update krb5.conf
```
# vi /etc/krb5.conf
```

results:
```
[logging]
 default = FILE:/var/log/krb5libs.log
 kdc = FILE:/var/log/krb5kdc.log
 admin_server = FILE:/var/log/kadmind.log

[libdefaults]
 default_realm = TWOFACTOR.NET
 dns_lookup_realm = false
 dns_lookup_kdc = false
 ticket_lifetime = 24h
 renew_lifetime = 7d
 forwardable = true

[realms]
 TWOFACTOR.NET = {
  kdc = ds1.twofactor.net 
  kdc = ds2.twofactor.net
 }

[domain_realm]
 .twofactor.net = TWOFACTOR.NET
 twofactor.net = TWOFACTOR.NET

```

Enable Samba and related services.
```
# chkconfig smb on
# chkconfig nmb on
# chkconfig winbind on
# service smb startrad
# service nmb start
# service winbind start
```

##Join FreeRadius host to twofactor domain & Test
```
# net join -U Administrator
Using short domain name -- TWOFACTOR
Joined 'RAD1' to dns domain 'twofactor.net'
```

In addition, verify 'trust secret' for the domain:
```
# wbinfo -t
checking the trust secret for domain TWOFACTOR via RPC calls succeeded
```

```
wbinfo -a administrator%Password1
plaintext password authentication failed
Could not authenticate user administrator with plaintext password
challenge/response password authentication succeeded
```
The plaintext password authentication error is expected as no plain-text passwords are stored in Active Directory.

Next, let's verify NTLM authentication using 'ntlm_auth'
```
ntlm_auth --request-nt-key --domain=TWOFACTOR --username=Administrator --password=<password>
NT_STATUS_OK: Success (0x0)

```

Permit user radiusd to access to `/var/lib/samba/winbindd_privileged` by adding it to the current group wbpriv then restart service radiusd.
```
usermod -G wbpriv radiusd
```

***configuring freeradius to use ntlm_auth***
need to review test and clean up. also, there must be a better guide on how to setup for longterm use or better option. unclear.

radtest administrator Password1 localhost 0 testing123


##Juniper
Edit `/etc/raddb/clients.conf`
```
client vpn.twofactor.net {
        ipaddr = 192.168.50.111
        secret = secret123
        shortname = vpn
        require_message_authenticator = no
        nastype = other
}

```


***********
http://deployingradius.com/documents/configuration/active_directory.html
wiki.freeradius.org/guide/FreeRADIUS-Active-Directory-Integration-HOWTO
http://itscblog.tamu.edu/joining-samba-to-a-windows-2008-r2-domain/serv