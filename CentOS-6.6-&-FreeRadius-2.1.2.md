#CentOS 6.6 & FreeRadius 2.1.2

```
# yum install freeradius freeradius-mysql freeradius-utils mysql-server php php-mysql
```

results:
```
================================================================================
 Package               Arch        Version                   Repository    Size
================================================================================
Installing:
 freeradius            x86_64      2.1.12-6.el6              base         1.4 M
 freeradius-mysql      x86_64      2.1.12-6.el6              base          56 k
 freeradius-utils      x86_64      2.1.12-6.el6              base         120 k
 mysql-server          x86_64      5.1.73-3.el6_5            base         8.6 M
 php                   x86_64      5.3.3-40.el6_6            updates      1.1 M
 php-mysql             x86_64      5.3.3-40.el6_6            updates       84 k
Installing for dependencies:
 apr                   x86_64      1.3.9-5.el6_2             base         123 k
 apr-util              x86_64      1.3.9-3.el6_0.1           base          87 k
 apr-util-ldap         x86_64      1.3.9-3.el6_0.1           base          15 k
 httpd                 x86_64      2.2.15-39.el6.centos      base         825 k
 httpd-tools           x86_64      2.2.15-39.el6.centos      base          75 k
 mysql                 x86_64      5.1.73-3.el6_5            base         894 k
 perl-DBD-MySQL        x86_64      4.013-3.el6               base         134 k
 php-cli               x86_64      5.3.3-40.el6_6            updates      2.2 M
 php-common            x86_64      5.3.3-40.el6_6            updates      527 k
 php-pdo               x86_64      5.3.3-40.el6_6            updates       78 k

Transaction Summary
================================================================================
Install      16 Package(s)

Total download size: 16 M
Installed size: 50 M
Is this ok [y/N]: 

```

alternative, with Daloradius support
```
# yum install freeradius freeradius-mysql freeradius-utils mysql-server php php-mysql php-gd php-pear-DB
```

results:
```
================================================================================
 Package               Arch        Version                   Repository    Size
================================================================================
Installing:
 freeradius            x86_64      2.1.12-6.el6              base         1.4 M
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
Install      20 Package(s)

Total download size: 17 M
Installed size: 53 M
Is this ok [y/N]: 

```

