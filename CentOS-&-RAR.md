#CentOS & RAR

##Configure RepoForge Repository
Download and install the appropriate rpm to create the repository files under `/etc/yum.repos.d`.
```
http://repoforge.org/use/
```

By default, RepoForge base repository is enabled. I do not feel this is desirable, thus
```
# vi /etc/yum.repos.d/rpmforge.repo
```

Update `[rpmforge]` to read as
```
enabled = 0
```
##Install packages
```
# yum --enabledrepo=rpmforge rar unrar
```

##Use
List archive contents
```
# unrar l <archive>
```

Test archive
```
# unrar t <archive>
```

Unpack archive w/directory structure
```
# unrar x <package>
```