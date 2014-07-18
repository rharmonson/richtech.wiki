#Audacious & CentOS 6.5
Unfortunately, CentOS nor EPEL repositories provide Audacious. Using ATrpms repository, you can install Audacious and dependcies, but be warned that EPEL and ATrpms will conflict. As a consequence, I install then disable the EPEL repository. Advisable to do the same for ATrpms and use `yum --enablerepo` to install Audacious.

##ATrpms Repository

###Import ATrpms Key
```
# rpm --import http://packages.atrpms.net/RPM-GPG-KEY.atrpms
```

###Install ATrpms package
```
# rpm -ivh http://dl.atrpms.net/all/atrpms-repo-6-7.el6.x86_64.rpm
```
Permissions on the repos is inconsistent with CentOS practices, so..
```
# chmod 644 /etc/yum.repos.d/atrpms*
```

Disable the repo to prevent future an unplanned updates.
```
# vi /etc/yum.repos.d/atrpms.repo
```
Update `[atrpms]` to `enabled=0`

##Install Audacious
```
yum install audacious
```