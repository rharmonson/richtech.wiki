# Alix APU1C4 & pfSense - SDCard & boot delay

When installing pfSense on the Alix APU1C4 using a sdcard, the boot loader will fail to mount and load from the boot partition. To correct the fault, use a kernel parameter to 'delay' mounting the sdcard.

1. boot using 9600 baud and interrupt to boot:
2. boot: set kern.cam.boot_delay="10000"

     I had difficulty mounting and found myself using the above and boot: set vfs.root.mountfrom.options=rw. No idea which really permitted me to make the changes.

3. boot: /boot/loader
4. # /etc/rc.conf_mount_rw
5. create a new file to avoid overwrites during updates, versus using loader.conf
	#vi /boot/loader.conf.local
	kern.cam.boot_delay="10000"
6. # /etc/rc.conf_mount_ro
	# exit