#Install Joomla 3 on CentOS 6.5 Minimal x86_64

##[CentOS 6.5 base installation guide](https://github.com/rharmonson/richtech/wiki/CentOS-6.5-Minimal-x86_64-Base-Installation-Guide)
Complete your base operating system installation or you can follow my guide by selecting this section's title. When following my guide, hold off on executing yum updates until after configuring EPEL and REMI repositories.

##EPEL Repository
Add the Extra Packages for Enterprise Linux repository. This is required to meet REMI repository requirements. See my guide here:
```
https://github.com/rharmonson/richtech/wiki/EPEL-Repository-on-CentOS-6.5
```

##REMI Repository
Add Remi Collet's repository to meet Joomla's PHP requirements. Guide here:
```
https://github.com/rharmonson/richtech/wiki/REMI-Repository-on-CentOS-6.5
```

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

Start mysqld
```
# service mysqld start
```

Configure MySQL

Respond with `y`es for each option. Don't forget the root password!
```
# /usr/bin/mysql_secure_installation
```

Enable mysqld to start on boot.
```
# chkconfig mysqld on
```

##PHP Configuration
Update php.ini to meet Joomla's requirements. Values may vary, but use the one below or research each to determine what will work best for you.
```
# vi /etc/php.ini
```

Below are the values I use, however, your mileage may vary. The post_max_size and upload_max_filesize are initially set to values too low to permit installing third party addons much less permit users to upload files. The upload_tmp_dir must be owned by the web service, i.e. apache.
```
output_buffering = Off
upload_tmp_dir = /var/www/html/temp
post_max_size = 30M
upload_max_filesize = 30M
```

##Apache2 (httpd) Configuration
Minor changes to Apache2 to reduce the ease of fingerprinting. Not a requirement, but advisable.
```
# vi /etc/httpd/conf/httpd.conf
```

Update the following:
```
ServerSignature Off
ServerTokens Prod
```

Lastly, enable apache2 to start on boot, test httpd.conf, then start httpd.
```
# chkconfig httpd on
# service httpd configtest
# service httpd start
```

##Firewall
Execute the iptables text user interface to permit http or web access to Joomla.
```
# system-config-firewall-tui
```

##Test
Open a browser, enter the URL to your Joomla host which should look something like `http://<ip address>/`, and if all is working, apache2's default web page will be displayed.
```
It works!

This is the default web page for this server.

The web server software is running but no content has been added, yet.
```

##Joomla Installation
At the time of the installation, Joomla 3.3.0 was the most current version. Update the URL below to reflect the version you want to install.
```
# wget http://joomlacode.org/gf/download/frsrelease/19393/158832/Joomla_3.3.0-Stable-Full_Package.zip
# unzip Joomla_3.3.0-Stable-Full_Package.zip -d /var/www/html/
# chown -R apache.apache /var/www/html
# cp /var/www/html/htaccess.txt /var/www/html/.htaccess
```

Browse to `https://<ip address>/joomla/` to continue with Joomla CMS configuration.

Note! United Kingdom English is the default language. Before removing the installation folder, install your preferred language(s), e.g. english-us.

##Other considerations
Global Configuration:
http://docs.joomla.org/J3.3:Global_configuration

Security Checklist:
http://docs.joomla.org/Security_Checklist

Search Engine Optimization:
http://docs.joomla.org/Portal:Search_Engine_Optimisation

Joomla Forums:
http://forum.joomla.org/