# Reflection
For this week, we were tasked with installing, updating, and configuring an Active Directory server and Vcenter. Going through the lab, I had minimal problems, other than my management system was unable to communicate with the DNS server properly for an extended period of time. The solution was none other than re-entering the DNS records. Once that was complete, the management system updated and was able to see the correct addresses with the hostnames given. Updating and installing took up the majority of time in this lab, if I were to do something differently, it would be to allow myself ample time for these updates. (I did not take the warning with enough weight)
## Installing the ISOs
* First we will need to enable ssh on ESXi
### Enabling ssh on ESXi
* You will want to get into the console for the super-ipmi
* We have this hosted on super-ipmiX.cyber.local
* Use the virtual keyboard to enter the configure mode (F2)
* Enter "Troubleshooting Options"
* In here you will find that you can enable/disable ssh
## Back to the installation
* If you want, edit /etc/hosts and add the superX so that you do not have to remember the ip address every time
* IMage
* Change directory to /vmfs/volumes
* From there find the data-stores 2 directory and then the ISOS
* Now do a wget from https://192.168.3.110/ISOFILE
## Active Directory Setup
* Start Server Manager, go to local server and assign the Ip Address, netmask, gateway, and DNS. If prompted to be discoverable select yes.
* Change Computer name to ad350-tanner, you can do so by going to "system" or properties from "this pc" and change the hostname
* Next select the manage menu and select "Add Roles and Features"
* When prompted for server roles select "Active Directory Domain Services" and "DNS"
* When promoting this server to a domain controller add a new forest named "tanner.local"
* After reboot go to the DNS manager, go to tanner.local and create a "New Host(A or AAAA) enter names and addresses for all of the machines so far and the vcenter machine
* Select Reverse Lookup Zones and create a new zone. Create it for 10.0.17 and one for 192.168.3
* To update the PTR go back to the host that was just made and uncheck and recheck update associated pointer. 
* Exit the DNS manager and go to the AD DS and select "Active Directory Users and Computers" 
* Create an admin user using the naming scheme "yourname-adm" and add it to the enterprise and domain admin groups
## Changing time to NTP
* use the following command "w32tm /config /manualpeerlist:pool.ntp.org /syncfromflags:MANUAL /update"
### Changing DNS server on mgmt
* remember to change the dns address and the domain name to 10.0.17.4 and yourname.local
## Installing Vcenter

## Updating Vsphere
* Login will be administrator@vsphere.local and whatever password was chosen
* Check for updates using the "CDRom + URL"
* Once the update is chosen, in this case, we are using version 7.0.3.00100
* Click stage and update
* It is important to note that the vcenter version should be equal to or newer than the ESXi host
## Installing Vmware tools
* Mount the drive and copy the .tar.gz file to desktop or wherever
* unzip it by using the following command `tar xzvf filename.tar.gz`
* go into the new directory that was created, and run the following command `sudo ./vmware-install.pl`

