# CentOS 7 and Cockpit

## Extras Repo
Cockpit packages reside in the Extras repository

```
$ sudo subscription-manager repos --enable rhel-7-server-extras-rpms
```

## Install
Install cockpit
```
$ sudo yum install cockpit
```

## Service

Enable (necessary?) and start cockpit

```
$ sudo systemctl enable cockpit
$ sudo systemctl start cockpit
```