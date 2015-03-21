# pfSense 2.2.1 Embedded: How to change the size of tmp and var

pfSense is an opensource firewall. The embedded version uses RAM for /tmp and /var. As a consequence they are only 40 mb and 60 mb, respectively.

1. Connect to pfsense either by SSH or serial console.
1. `# vi /etc/rc.embedded`
1. Update the variables for tmp and/or var as appropriate
1. `:wq` then reboot

Done!