#Joomla 3 on CentOS 6.5 Minimal x86_64

##[CentOS 6.5 base installation guide](https://github.com/rharmonson/richtech/wiki/CentOS-6.5-Minimal-x86_64-Base-Installation-Guide)
Complete your base operating system installation or you can follow my guide by selecting this section's title. When following my guide, hold off on executing yum updates until after Yum Priorities plugin is installed and configured.

##[EPEL Repository](https://github.com/rharmonson/richtech/wiki/EPEL-Repository-on-CentOS-6.5)
Add the Extra Packages for Enterprise Linux repository. This is required to meet REMI repo requirements.

##[REMI Repository](https://github.com/rharmonson/richtech/wiki/REMI-Repository-on-CentOS-6.5)
Add Remi Collet's repository to meet Joomla's PHP requirements.

##Install Prerequisites
```
yum install open-vm-tools system-config-firewall-tui system-config-network-tui httpd mysql-server php php-mysql wget unzip
```

Results:
```
Dependencies Resolved

================================================================================
 Package                      Arch     Version                  Repository
																		   Size
================================================================================
Installing:
 httpd                        x86_64   2.2.15-30.el6.centos     updates   821 k
 mysql-server                 x86_64   5.1.73-3.el6_5           updates   8.6 M
 open-vm-tools                x86_64   9.4.0-8.el6              epel      401 k
 php                          x86_64   5.3.3-27.el6_5           updates   1.1 M
 php-mysql                    x86_64   5.3.3-27.el6_5           updates    81 k
 system-config-firewall-tui   noarch   1.2.27-5.el6             base       37 k
 unzip                        x86_64   6.0-1.el6                base      149 k
 wget                         x86_64   1.12-1.11.el6_5          updates   483 k
Installing for dependencies:
 apr                          x86_64   1.3.9-5.el6_2            base      123 k
 apr-util                     x86_64   1.3.9-3.el6_0.1          base       87 k
 apr-util-ldap                x86_64   1.3.9-3.el6_0.1          base       15 k
 dbus                         x86_64   1:1.2.24-7.el6_3         base      207 k
 httpd-tools                  x86_64   2.2.15-30.el6.centos     updates    73 k
 libdnet                      x86_64   1.12-6.el6               epel       28 k
 libicu                       x86_64   4.2.1-9.1.el6_2          base      4.9 M
 mailcap                      noarch   2.1.31-2.el6             base       27 k
 mysql                        x86_64   5.1.73-3.el6_5           updates   894 k
 perl                         x86_64   4:5.10.1-136.el6         base       10 M
 perl-DBD-MySQL               x86_64   4.013-3.el6              base      134 k
 perl-DBI                     x86_64   1.609-4.el6              base      705 k
 perl-Module-Pluggable        x86_64   1:3.90-136.el6           base       40 k
 perl-Pod-Escapes             x86_64   1:1.04-136.el6           base       32 k
 perl-Pod-Simple              x86_64   1:3.13-136.el6           base      212 k
 perl-libs                    x86_64   4:5.10.1-136.el6         base      578 k
 perl-version                 x86_64   3:0.77-136.el6           base       51 k
 php-cli                      x86_64   5.3.3-27.el6_5           updates   2.2 M
 php-common                   x86_64   5.3.3-27.el6_5           updates   525 k
 php-pdo                      x86_64   5.3.3-27.el6_5           updates    75 k

Transaction Summary
================================================================================
Install      28 Package(s)

Total download size: 33 M
Installed size: 104 M
```

##Upgrade PHP
Joomla's PHP requirements are not met if only using CentOS and EPEL repos, thus upgrade from REMI. As a side effect, MySQL is updated as well. Note you can update using remi-php55 or remi-php56.
```
# yum --disablerepo="*" --enablerepo="remi" upgrade
```

Results:
```
================================================================================
 Package               Arch          Version                  Repository   Size
================================================================================
Updating:
 mysql                 x86_64        5.5.37-1.el6.remi        remi        5.8 M
 mysql-libs            x86_64        5.5.37-1.el6.remi        remi        776 k
 mysql-server          x86_64        5.5.37-1.el6.remi        remi         10 M
 php                   x86_64        5.4.28-1.el6.remi        remi        2.7 M
 php-cli               x86_64        5.4.28-1.el6.remi        remi        2.6 M
 php-common            x86_64        5.4.28-1.el6.remi        remi        930 k
 php-mysql             x86_64        5.4.28-1.el6.remi        remi        136 k
 php-pdo               x86_64        5.4.28-1.el6.remi        remi        120 k
Installing for dependencies:
 compat-mysql51        x86_64        5.1.54-1.el6.remi        remi        1.4 M

Transaction Summary
================================================================================
Install       1 Package(s)
Upgrade       8 Package(s)

Total download size: 24 M
```

##MySQL Configuration


##PHP Configuration


##Apache2 Configuration


##Other considerations
