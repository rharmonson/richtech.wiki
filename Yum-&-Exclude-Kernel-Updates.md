#Yum & Exclude Kernel Updates

How do I prevent yum from Updating the Kernel permanently?

Edit `/etc/yum.conf` file, enter:
```
# vi /etc/yum.conf
```
Append/modify exclude directive line under `[main]` section, enter:
```
exclude=kernel*
```