# Reflection
* In this lab we were tasked with creating a nested environment in our Vcenter environment. Going through this lab, I experienced minimal problems.
## Creating DNS records for the nested systems
* First we want to create a dns and ptr record for the systems
* To check the that the records were created, enter the following command, _Get-DnsServerResourceRecord -ZoneName tanner.local -RRType A_ 
## Creating an OVF Template
* You can deploy an OVF file by selecting the template from the URL provided: http://192.168.3.110/ova/Nested_ESXi7
* Setting the network IPs: network 1: 10.0.17.20, network 2: 10.0.17.30, Network 3: 10.0.17.40
* Allow SSH and give it your public key from the management system
* Set the time to pool.ntp.org
## Editing internal network settings
* Edit the settings of sys350-internal, go to security, and override and accept the "Promiscuous mode" and "Forged Transmits"
* Once this is done, add these as hosts on the vcenter client
## Creating Ubnutu and CentOS templates
### Ubuntu and CentOS config
* 350-Internal
* Stick with defaults
* VM Should get a DHCP IP Address
* Add a deployer user and password
* install open-vm-tools
* install perl if it's not already intalled
* Powerdown
* Remove the CD, point it to client device
* Take a snapshot called Base
## 
