#Yum & Exclude Kernel Updates

How exclude updating the kernel permanently?

Edit `/etc/yum.conf` file, enter:
```
# vi /etc/yum.conf
```
Append or modify exclude directive line under `[main]` section, enter:
```
exclude=kernel*
```