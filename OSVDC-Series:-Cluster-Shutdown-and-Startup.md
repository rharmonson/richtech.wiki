#Cluster Shutdown and Startup

Revised: July 15, 2016: add `--mode=local` prior to `poweroff`

Article 9 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Cluster Shutdown

1. Using oVirt, shutdown all virtual machines but oVirt Engine Appliance
1. Execute from a Compute host, `hosted-engine --set-maintenance --mode=global`
1. Execute from a Compute host, `hosted-engine --vm-shutdown`
1. Execute `hosted-engine --vm-status` until stat is "down"
1. Execute `hosted-engine --set-maintenance --mode=local` on each Compute host
1. Execute `poweroff` on each Compute host
1. Using either SSH or Web Portal, shutdown Storage host
	 
##Cluster Startup

1. Power on Storage host and wait until options menu is displayed
1. Power on the Compute hosts and wait until startup is complete
1. Execute `hosted-engine --vm-start`
1. Execute `hosted-engine --vm-status` until "status-up-to-date: True" and
"score: 3400"
1. Execute `hosted-engine --set-maintenance --mode=none`
1. Wait five or so minutes for the appliance to finish loading
1. oVirt's web portal should be up and requesting authentication credentials

##Compute Host Shutdown & Startup

To shutdown one Compute host, use oVirt and navigate to Clusters > Default > Hosts, right mouse-click the Compute host to enter "Maintenance" then SSH to the Compute host and execute `poweroff`. To startup one Compute host, power on then wait until services are all running. As before, connect to oVirt, navigate to the Compute host, then select "Activate."

##Storage Host

The Storage host cannot be shutdown without a real risk of data corruption as long as a virtual machine including the oVirt Appliance is operational. As a precaution, I would advise shutting down the Compute hosts then the Storage host. Not strictly required but if you make it a practice, you will reduce the possibility of abruptly powering off storage and, potentially, corrupting virtual machines.

##Next
Next article in the series is [oVirt Storage and Networking](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-oVirt-Storage-and-Network).