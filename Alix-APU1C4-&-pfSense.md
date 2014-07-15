# Alix APU1C4 & pfSense

1. boot using 9600 baud and interupt to boot:
2. boot: set kern.cam.boot_dealy="10000"
(maybe, boot: set vfs.root.mountfrom.options=rw)
3. boot: /boot/loader
4. # /etc/rc.conf_mount_rw
5. create a new file to avoid overwrites during updates, versus using loader.conf
	#vi /boot/loader.conf.local
	kern.cam.boot_delay="10000"
6. # /etc/rc.conf_mount_ro
	# exit