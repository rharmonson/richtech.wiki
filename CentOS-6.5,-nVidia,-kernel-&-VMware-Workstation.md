#DRAFT

base install
update, including kernel, kernel-headers, kernel-devel
before installing NVIDIA drivers, you need to know your driver product type by using following command.
```
# lspci -nn | grep VGA
```
remove nouveau display driver; follow tutorial below very carefully.
resource:
```
http://www.tecmint.com/install-nvidia-drivers-in-linux/
```
Disable Nouveau Driver

open `/etc/modprobe.d/blacklist.conf` in your favourite editor and add “blacklist nouveau”, ofcourse without double-quotes.
```
blacklist nouveau
```

Next create a new `initramfs` file and taking backup of existing.
```
# mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.bak  
# dracut -v /boot/initramfs-$(uname -r).img $(uname -r)
```

Reboot the machine. Login into command mode using Alt+F4 / ALT+F5 as root.
```
# reboot
```

startx
install vmware workstation
reboot
validate services run
install nvidia driver
Once you in command line mode, next go to the folder where you’ve downloaded NVIDIA driver and run the script as show. If any dependency, you need to Yum the required packages.
```
./NVIDIA-Linux*.run
```

Once installation is complete, generate xorg.conf file using following command.
```
# X -configure
```

Copy xorg.conf.new as /etc/X11/xorg.conf.
```
# cp /root/xorg.conf.new /etc/X11/xorg.conf
```

Now switch to X Window as root user by typing.

# init 5

Launch NVIDIA configuration window and set the Resolution, manually, and at last click on ‘Save to X Configuration File‘ and quit. For reference, follow the screen shot added below.


reboot
verify services and startx
verify vmware workstation
vi /etc/yum.conf and exclude=kernel*
done
