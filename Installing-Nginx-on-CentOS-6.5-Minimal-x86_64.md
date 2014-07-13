#(DRAFT) Installing Nginx on CentOS 6.5 Minimal x86_64

##CentOS 6.5 Minimal x86_64 Base Installation Guide
Complete a base build to your preference or you can follow my guide found here:
```
https://github.com/rharmonson/richtech/wiki/CentOS-6.5-Minimal-x86_64-Base-Installation-Guide
```

##EPEL Repository
As a standard, I use the Extra Packages for Enterprise Linux, e.g. open-vm-tools.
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

Logoff then login may be required for changes to take affect.

##Install Nginx
```
# yum install nginx
```

Results with:
```
Installed: nginx.x86_64 0:1.4.7-1.el6.ngx
```