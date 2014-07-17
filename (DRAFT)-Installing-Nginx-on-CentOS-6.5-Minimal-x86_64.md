#(DRAFT) Installing Nginx on CentOS 6.5 Minimal x86_64

##CentOS 6.5 Minimal x86_64 Base Installation Guide
Complete a base operating system build to your preference or you can follow my guide found here:
```
https://github.com/rharmonson/richtech/wiki/CentOS-6.5-Minimal-x86_64-Base-Installation-Guide
```

##EPEL Repository
As a standard, I use the Extra Packages for Enterprise Linux, e.g. open-vm-tools and ntfs-3g. With this specific build, EPEL is not a requirement but advisable.
```
https://github.com/rharmonson/richtech/wiki/EPEL-Repository-on-CentOS-6.5
```

##Nginx Repository

Reference:
```
http://wiki.nginx.org/Install#Official_Red_Hat.2FCentOS_packages
```

To add the Nginx repository, create a file named /etc/yum.repos.d/nginx.repo and paste the configurations below:
```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

alternatively, you can use this one-liner:
```
echo -e "[nginx]\nname=nginx repo\nbaseurl=http://nginx.org/packages/centos/\$releasever/\$basearch\nenabled=1\ngpgcheck=0" > /etc/yum.repos.d/nginx.repo
```

##Install Nginx
```
# yum install nginx
```

Results with installing the current stable binaries for CentOS. At the time of my initial install, nginx 1.4 was the stable version, but at the time of this writing version 1.6 is now available.
```
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package nginx.x86_64 0:1.6.0-2.el6.ngx will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package        Arch            Version                    Repository      Size
================================================================================
Installing:
 nginx          x86_64          1.6.0-2.el6.ngx            nginx          336 k

Transaction Summary
================================================================================
Install       1 Package(s)

Total download size: 336 k
Installed size: 826 k
Is this ok [y/N]:
```

Nginx to auto-start and shutdown with host reboots.
```
chkconfig nginx on
```

##SELinux
By default SELinux is enforcing. Initially, let's change it to permissive.
```
# vi /etc/selinux/conf
```

Update the value of SELINUX to permissive, then save.

Next log off then on or execute the following set SELinux in permissive mode for this session.
```
# setenforce 0
```

See my guide given below for an example on how to create a SELinux module.
```
https://github.com/rharmonson/richtech/wiki/Installing-Tracks-2.2.2-on-CentOS-6.5-Minimal-x86_64#selinux-passenger-module
```

##Firewall
Execute the iptables text user interface to permit http or web access to Nginx.
```
# system-config-firewall-tui
```

##Done
At this point, nginx is installed but not configured. I use nginx, primarily, as a reverse proxy, but it is a very efficient web server. Under the section titled "Other Considerations," I provide references to helpful resources in addition to a very simple setup for a static host and a second using dynamic content.

##Other Considerstions

Nginx Beginner's guide
```
http://nginx.org/en/docs/beginners_guide.html
```

Book: Nginx HTTP Server
```
https://www.packtpub.com/nginx-http-server-for-web-applications/book
```

Top 20 Nginx WebServer Best Security Practices
```
http://www.cyberciti.biz/tips/linux-unix-bsd-nginx-webserver-security.html
```

NGINX HTTP(S) Reverse Proxy with ModSecurity Protection
```
http://www.stan.gr/2014/02/nginx-reverse-proxy-with-modsecurity.html
```

Nginx Pitfalls
```
http://wiki.nginx.org/Pitfalls
```