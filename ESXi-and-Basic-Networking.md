## Reflection
In this week's lab, I went through and set up ESXi on a SuperMicro Server, configured data stores, created internal virtual networks, and configured a firewall and management system. This was all done on a Champlain College physical server located on campus. The objective of this lab was to gain familiarity with ESXi and deploy basic services. I did not experience any difficulties with this lab other than the normal misconfigured address here and there. 

### ESXi Installation/Configuration
* Log onto the SuperMicro server using the following address
https://super-ipmiX.cyber.local where X is your given number
* Use the provided login credentials
#### Once Logged in
* Select 'Remote Control' > 'Console Redirection' > 'Launch Console' This will download a java applet that will allow you to have a remote console on your system
![esxi java applet](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/0f22fcbcca89f74defb81cc68b798f8ea7cbadeb/ESXi_java_applet.PNG)
* Once you see the console above, click 'virtual media' > 'virtual storage' and a menu like this should appear
![esxi virtual storage](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/esxi_virtual_storage.PNG)
* From here you will want to select the file type as ISO and select the wanted file, in this case, you will want it to be the 'VMware-VMvisor-Installer-7.0.0' Once that is selected, click the plugin and ok option.
## VMWare installer
* If done correctly, reboot the machine and press F11 on the virtual keyboard to bring up the boot selection, pick the UEFI Virtual CDROM and boot the installer
![UEFI CDROM Select](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/UEFI_CDROM_Select.PNG)
![install success](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_install_success.PNG)
* Now you will need to select the drive that you want this VMware installed on, select the smaller of the two drives
![drive selection](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_drive_selection.PNG)
* Go through the installer, select the defaults as you go
* Once installed, unplug the Virtual media from the Virtual Storage when complete.
![remove install media](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/Removing_installation_media.PNG)
* Reboot the box and you should see a DHCP address from Foster
![esxi dhcp](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_DHCP.PNG)
* Now you will want to customize the system to give it a static address and direct it to the correct DNS
![esxi ipv4](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_IPv4.PNG)
![esxi network apply](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_network_apply.PNG)
* Once the settings are correctly configured like above, make sure to apply!

### Configuring DataStores
* First we want to rename the data-store to "datatore1-superX"
* Next we want to add a new data store, select "New Datastore" and name it "datastore2-superX"
* Create a directory named "ISOS"
* For this setup we will want to upload our ISOS from our cyber.local remote drive
![datastore](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_datastore_isos.PNG)
* In the end it will look like this
### Configuring vSwitches
* For this you will want to go to the networking tab in ESXi
* Click the virtual switches tab and select "Add standard virtual switch"
* From here we will configure our 350-internal vswitch
* In the end it will look like this
![vswitch](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/vswitch_proof.PNG)
### Configuring pfsense


Console Redirection
- Select console redirection, launch java applet, Under Virtual Media select Virtual Storage, Change type to ISO file, Select file from shared network drive under @cyber.local user