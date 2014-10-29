# Promiscuous Mode
Linux vmnet devices by default can only be modified by root, thus running VMware Workstation as root is required to run hosts or virtual appliances using network interfaces in promiscuous mode. Unless you do the following:

1. Create a group, promiscuous; `# groupadd promiscuos`
1. Add a user to the group; `# usermod -g -G promiscous <useraccount>`
1. Modify VMware network device privileges; `# chmod g+rw /dev/vmnet*`
1. Changes will not be instated after a reboot, thus edit `# vi /etc/rc.d/rc.local`
1. Append `chgrp promiscuous /dev/vmnet*`
1. Append `chmod g+rw /dev/vmnet*`
1. Exit saving changes then reboot.
1. Done.