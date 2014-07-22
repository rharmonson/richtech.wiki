#CentOS 6.5, nVidia, kernel & VMware Workstation

##Install and Update
Complete CentOS 6.5 base operating system installation.
Configure repositories, i.e. EPEL.
Update everything including kernel using `yum update`.
Install kernel-headers, kernel-devel, gcc, and dependencies.

##VMware Workstation
Complete VMware Workstation 10 installation.
Reboot, hit escape at the CentOS loading screen, and verify VMware services start without issue.
Lauch VMware Workstation to verify it starts without errors and close. Note if you attempt to launch virtual machines (VM)Vusing the 3D display option, VMware Workstation or xorg may crash out. Wait until nVidia is installed to test VMs.

##Display Driver

###Identify Display
Before installing nVidia drivers, you need to know your product type by using following command.
```
# lspci -nn | grep VGA
```

###Blacklist Nouveau Driver
Next, we need to remove the nouveau display driver. Warning! If you do not recompile initramfs, you may not be able to boot. Follow the instructions.

resource:
```
http://www.tecmint.com/install-nvidia-drivers-in-linux/
```

Edit `/etc/modprobe.d/blacklist.conf` in your favorite editor and add “blacklist nouveau."
```
# vi /etc/modprobe.d/blacklist.conf
```

Update to include:
```
blacklist nouveau
```

###Create New initramfs

Backup `initramfs`.
```
# mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.bak
```

Create new `initramfs`.
```
# dracut -v /boot/initramfs-$(uname -r).img $(uname -r)
```

Reboot the machine to init mode 3 or use alt+f4 / alt+f5.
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
