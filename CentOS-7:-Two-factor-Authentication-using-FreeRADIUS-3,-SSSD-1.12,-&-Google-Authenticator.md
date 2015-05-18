#CentOS 7: Two-factor Authenticatyion using FreeRADIUS 3, SSSD 1.12, & Google Authenticator

##FreeRADIUS


###Install FreeRADIUS
```
[root@2fcosrad7 ~]# yum install freeradius freeradius-utils
```

Results with:
```
================================================================================
 Package                      Arch        Version               Repository
                                                                           Size
================================================================================
Installing:
 freeradius                   x86_64      3.0.4-6.el7           base      985 k
 freeradius-utils             x86_64      3.0.4-6.el7           base      188 k
Installing for dependencies:
 apr                          x86_64      1.4.8-3.el7           base      103 k
 apr-util                     x86_64      1.5.2-6.el7           base       92 k
 boost-system                 x86_64      1.53.0-23.el7         base       39 k
 boost-thread                 x86_64      1.53.0-23.el7         base       56 k
 libtalloc                    x86_64      2.1.1-1.el7           base       30 k
 log4cxx                      x86_64      0.10.0-16.el7         base      452 k
 perl                         x86_64      4:5.16.3-285.el7      base      8.0 M
 perl-Carp                    noarch      1.26-244.el7          base       19 k
 perl-Compress-Raw-Bzip2      x86_64      2.061-3.el7           base       32 k
 perl-Compress-Raw-Zlib       x86_64      1:2.061-4.el7         base       57 k
 perl-DBI                     x86_64      1.627-4.el7           base      802 k
 perl-Data-Dumper             x86_64      2.145-3.el7           base       47 k
 perl-Encode                  x86_64      2.51-7.el7            base      1.5 M
 perl-Exporter                noarch      5.68-3.el7            base       28 k
 perl-File-Path               noarch      2.09-2.el7            base       26 k
 perl-File-Temp               noarch      0.23.01-3.el7         base       56 k
 perl-Filter                  x86_64      1.49-3.el7            base       76 k
 perl-Getopt-Long             noarch      2.40-2.el7            base       56 k
 perl-HTTP-Tiny               noarch      0.033-3.el7           base       38 k
 perl-IO-Compress             noarch      2.061-2.el7           base      260 k
 perl-Net-Daemon              noarch      0.48-5.el7            base       51 k
 perl-PathTools               x86_64      3.40-5.el7            base       82 k
 perl-PlRPC                   noarch      0.2020-14.el7         base       36 k
 perl-Pod-Escapes             noarch      1:1.04-285.el7        base       50 k
 perl-Pod-Perldoc             noarch      3.20-4.el7            base       87 k
 perl-Pod-Simple              noarch      1:3.28-4.el7          base      216 k
 perl-Pod-Usage               noarch      1.63-3.el7            base       27 k
 perl-Scalar-List-Utils       x86_64      1.27-248.el7          base       36 k
 perl-Socket                  x86_64      2.010-3.el7           base       49 k
 perl-Storable                x86_64      2.45-3.el7            base       77 k
 perl-Text-ParseWords         noarch      3.29-4.el7            base       14 k
 perl-Time-HiRes              x86_64      4:1.9725-3.el7        base       45 k
 perl-Time-Local              noarch      1.2300-2.el7          base       24 k
 perl-constant                noarch      1.27-2.el7            base       19 k
 perl-libs                    x86_64      4:5.16.3-285.el7      base      687 k
 perl-macros                  x86_64      4:5.16.3-285.el7      base       42 k
 perl-parent                  noarch      1:0.225-244.el7       base       12 k
 perl-podlators               noarch      2.5.1-3.el7           base      112 k
 perl-threads                 x86_64      1.87-4.el7            base       49 k
 perl-threads-shared          x86_64      1.43-6.el7            base       39 k
 tncfhh                       x86_64      0.8.3-16.el7          base      680 k
 tncfhh-libs                  x86_64      0.8.3-16.el7          base      160 k
 tncfhh-utils                 x86_64      0.8.3-16.el7          base       33 k
 xerces-c                     x86_64      3.1.1-6.el7           base      878 k

Transaction Summary
================================================================================
Install  2 Packages (+44 Dependent packages)

Total download size: 16 M
Installed size: 51 M
Is this ok [y/d/N]:
```

###Configure FreeRADIUS

Edit radiusd.conf
```
[root@2fcosrad7 ~]# vi /etc/raddb/radiusd.conf
```

Locate `user` and `group`
```
user = radiusd
group = radiusd
```

Update
```
#user = radiusd
#group = radiusd
user = root
group = root
```

Edit sites-enabled/default
```
[root@2fcosrad7 ~]# vi /etc/raddb/sites-enabled/default
```

Locate `pam`
```
        #  Pluggable Authentication Modules.
#       pam
```

Update
```
        #  Pluggable Authentication Modules.
        pam
```

Enable pam module
```
[root@2fcosrad7 ~]# ln -s /etc/raddb/mods-available/pam /etc/raddb/mods-enabled/pam
```

Results with
```
[root@2fcosrad7 ~]# ls /etc/raddb/mods-enabled/pam
/etc/raddb/mods-enabled/pam
```

Configure clients.conf
```
[root@2fcosrad7 ~]# vi /etc/raddb/clients.conf
```

Add the following above "client localhost {" where the IP address is the client or VPN solution, e.g. Juniper SSL or SoftEther:
```
client 172.16.1.23 {
        ipaddr = 172.16.1.23
        secret = secret123
        require_message_authenticator = no
        nas_type = other
}
```

Configure 'users'
```
[root@2fcosrad7 ~]# vi /etc/raddb/users
```

Locate the following:
```	
#DEFAULT Group == "disabled", Auth-Type := Reject
# Reply-Message = "Your account has been disabled."
#
```

Update as follows:
```
DEFAULT Group == "disabled", Auth-Type := Reject
Reply-Message = "Your account has been disabled."

DEFAULT Auth-Type := PAM
```

###Test with UNIX account

Start radiusd in debug mode
```
[root@2fcosrad7 ~]# radiusd -X
```

Create user
```
[root@2fcosrad7 ~]# useradd raduser
[root@2fcosrad7 ~]# passwd raduser
Changing password for user raduser.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

Use radtest from radiusd-util package using a local unix account.
```
[root@2fcosrad7 ~]# radtest raduser Password1 localhost 0 testing123
Sending Access-Request Id 194 from 0.0.0.0:39289 to 127.0.0.1:1812
        User-Name = 'raduser'
        User-Password = 'Password1'
        NAS-IP-Address = 172.16.1.25
        NAS-Port = 0
        Message-Authenticator = 0x00
Received Access-Accept Id 194 from 127.0.0.1:1812 to 127.0.0.1:39289 length 20
```

A "Received Access-Accept" should be the response, otherwise you will receive a reject. If so, backup and check your work and correct errors before proceeding.

##SSSD

###Install SSSD
```
[root@2fcosrad7 ~]# yum install sssd realmd adcli
```

Results with
```
================================================================================
 Package                Arch        Version                  Repository    Size
================================================================================
Installing:
 adcli                  x86_64      0.7.5-4.el7              base          96 k
 realmd                 x86_64      0.14.6-6.el7             base         234 k
 sssd                   x86_64      1.12.2-58.el7_1.6        updates       79 k
Installing for dependencies:
 PackageKit-glib        x86_64      0.8.9-11.el7.centos      base         124 k
 bind-libs              x86_64      32:9.9.4-18.el7_1.1      updates      1.0 M
 bind-utils             x86_64      32:9.9.4-18.el7_1.1      updates      199 k
 c-ares                 x86_64      1.10.0-3.el7             base          78 k
 cups-libs              x86_64      1:1.6.3-17.el7           base         354 k
 cyrus-sasl-gssapi      x86_64      2.1.26-17.el7            base          40 k
 libarchive             x86_64      3.1.2-7.el7              base         317 k
 libbasicobjects        x86_64      0.1.1-24.el7             base          24 k
 libcollection          x86_64      0.6.2-24.el7             base          40 k
 libdhash               x86_64      0.4.3-24.el7             base          27 k
 libini_config          x86_64      1.1.0-24.el7             base          50 k
 libipa_hbac            x86_64      1.12.2-58.el7_1.6        updates       85 k
 libldb                 x86_64      1.1.17-2.el7             base         122 k
 libnfsidmap            x86_64      0.25-11.el7              base          46 k
 libpath_utils          x86_64      0.2.1-24.el7             base          27 k
 libref_array           x86_64      0.1.4-24.el7             base          26 k
 libsmbclient           x86_64      4.1.12-21.el7_1          base         120 k
 libsss_idmap           x86_64      1.12.2-58.el7_1.6        updates       90 k
 libsss_nss_idmap       x86_64      1.12.2-58.el7_1.6        updates       89 k
 libtdb                 x86_64      1.3.0-1.el7              base          44 k
 libtevent              x86_64      0.9.21-3.el7             base          31 k
 libwbclient            x86_64      4.1.12-21.el7_1          base          89 k
 oddjob                 x86_64      0.31.5-4.el7             base          69 k
 oddjob-mkhomedir       x86_64      0.31.5-4.el7             base          38 k
 psmisc                 x86_64      22.20-8.el7              base         140 k
 pytalloc               x86_64      2.1.1-1.el7              base          13 k
 python-sssdconfig      noarch      1.12.2-58.el7_1.6        updates      111 k
 samba-common           x86_64      4.1.12-21.el7_1          base         708 k
 samba-libs             x86_64      4.1.12-21.el7_1          base         4.3 M
 sssd-ad                x86_64      1.12.2-58.el7_1.6        updates      184 k
 sssd-client            x86_64      1.12.2-58.el7_1.6        updates      142 k
 sssd-common            x86_64      1.12.2-58.el7_1.6        updates      1.0 M
 sssd-common-pac        x86_64      1.12.2-58.el7_1.6        updates      118 k
 sssd-ipa               x86_64      1.12.2-58.el7_1.6        updates      220 k
 sssd-krb5              x86_64      1.12.2-58.el7_1.6        updates      115 k
 sssd-krb5-common       x86_64      1.12.2-58.el7_1.6        updates      174 k
 sssd-ldap              x86_64      1.12.2-58.el7_1.6        updates      195 k
 sssd-proxy             x86_64      1.12.2-58.el7_1.6        updates      112 k

Transaction Summary
================================================================================
Install  3 Packages (+38 Dependent packages)

Total download size: 11 M
Installed size: 31 M
Is this ok [y/d/N]:
```

Join host, 2fcosrad7, to domain 2factor.net. You can also use `-U` to specify an administrator account. Use man to review options including specifying OU to create the computer object.
```
[root@2fcosrad7 ~]# realm join 2factor.net
Password for Administrator:
```

After you provide valid credentials with the appropriate privileges, a computer object and DDNS record are created.

Specify existing Active Directory group vpnusers.
```
realm permit -g vpnusers
```

Alternatively, you use --group versus -g

###Test SSSD

Utilize a group member, richard, of vpnusers to login at the console or SSH.
```
CentOS Linux 7 (Core)
Kernel 3.10.0-229.1.2.el7.x86_64 on an x86_64

2fcosrad7 login: richard@2factor.net
Password:
Creating home directory for richard@2factor.net.
[richard@2factor.net@2fcosrad7 ~]$
```

Done.

###Test SSSD & RADIUS

Start FreeRADIUS in debug mode:
```
[root@2fcosrad7 ~]# radiusd -X
```

Open another shell and use the `radtest` utility and use an Active Directory user that is a member of the group vpnusers.
```
[root@2fcosrad7 ~]# radtest richard@2factor.net Password1 localhost 0 testing123
```

Results should containt `Access-Accept` otherwise, backup and check your work.
```
Sending Access-Request Id 251 from 0.0.0.0:53104 to 127.0.0.1:1812
        User-Name = 'richard@2factor.net'
        User-Password = 'Password1'
        NAS-IP-Address = 172.16.1.25
        NAS-Port = 0
        Message-Authenticator = 0x00
Received Access-Accept Id 251 from 127.0.0.1:1812 to 127.0.0.1:53104 length 20
```

Success results with "Received Access-Accept."

##Google Authenticator