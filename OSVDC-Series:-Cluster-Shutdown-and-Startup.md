#Cluster Shutdown and Startup

Revised: July 15, 2016: Corrections!

Article 9 of the [Open Source Virtual Data Center Series](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-How-to-Build-an-Open-Source-Virtual-Data-Center)

##Cluster Shutdown

1. Using the oVirt Engine Admin portal, shutdown all virtual machines but the oVirt Engine Appliance
1. Execute from a Compute host, `hosted-engine --set-maintenance --mode=global`
1. Execute from a Compute host, `hosted-engine --vm-shutdown`
1. Execute `hosted-engine --vm-status` until Engine status reads "down"
1. For each Compute host, execute `hosted-engine --set-maintenance --mode=local` then `poweroff`
1. Using either SSH or Web Portal, shutdown Storage host
	 
##Cluster Startup

1. Power on Storage host and wait until options menu is displayed
1. Power on the Compute hosts and wait until startup is complete
1. Connect via SSH to one of the Compute hosts
1. Execute `hosted-engine --set-maintenance --mode=global` to exit local maintenance for that Compute host
1. Execute `hosted-engine --vm-status` and wait until the Compute host score reads `score: 3400` before proceeding
1. Execute `hosted-engine --vm-start`
1. Execute `hosted-engine --vm-status` until `Engine status : {"health": "good", "vm": "up", "detail": "up"}`
1. Execute `hosted-engine --set-maintenance --mode=none` to exit Global Maintenance mode for the cluster
1. Connect to the oVirt Engine Admin portal (may take five minutes to load the first time)
1. Select the other Compute hosts for the cluster and select "Activate" to exit Local Maintenance mode


***

**Note:**

If you forget to execute `hosted-engine --set-maintenance --mode=none`, you will not be able to new create virtual machines until you exit Global Maintenance mode.
***

##Cluster Storage Host

The Storage host cannot be shutdown without a real risk of data corruption as long as a virtual machine including the oVirt Engine Appliance is operational. As a precaution, I would advise shutting down the Compute hosts then the Storage host. Not strictly required but if you make it a practice, you will reduce the possibility of abruptly powering off storage and, potentially, corrupting virtual machines.

##Single Compute Host Shutdown & Startup

Shutdown

1. Connect to the oVirt Engine Admin portal
1. Navigate to "Clusters"
1. Select "Default"
1. Select "Hosts"
1. Right mouse-click the Compute host to enter "Maintenance"
1. Connect via SSH to the Compute host and execute `poweroff`

Startup

1. Power on then wait until services are all running
1. Connect to the oVirt Engine Admin portal
1. Navigate to "Clusters"
1. Select "Default"
1. Select "Hosts"
1. Right mouse-click the Compute host to "Activate"

##Next
Next article in the series is [oVirt Storage and Networking](https://github.com/rharmonson/richtech/wiki/OSVDC-Series:-oVirt-Storage-and-Network).