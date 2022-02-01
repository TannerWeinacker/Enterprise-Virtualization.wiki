# Reflection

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

