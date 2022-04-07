## Reflection
The image deployment was very similar to that in Vshpere. The creation of the VM using Virtual Machine Manager was a great experience, taking a VM and setting it up to be in a deployable state was a very straightforward and fun task. 
## Using Virtual Machine Manager

*Installing Virtual Based Manager*  

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst`  
`sudo apt install virt-manager`
`virt-manager`  
`sudo systemctl is-active libvirtd`  

*Adding user to libvirt group*  
`usermod -aG libvirt _username_`  

## Creating the Virtual Machine
`virt-manager`  
This will bring you into the virtual machine manager, from here select _Create a new virtual machine_  
![image](https://user-images.githubusercontent.com/70591825/162289370-0d2f0cc8-2f77-40ac-9b97-b2559b64188c.png)  
Select the ISO and define the OS  
Give it 4GB of memory and 2 CPUs and 30GB of space, select raw format, give it a name and check the box "Customize configuration before installing"  
![image](https://user-images.githubusercontent.com/70591825/162290874-a945f6dc-f12e-4ad1-9457-d175f4143120.png)  

Once you are in the install process, you will need to load a driver to install the OS on    
Select the "Driver\NetKVM\2k19\amd64\netkvm.inf" driver and you should be able to select the drive from there.  
Once the OS is downloaded, you will want to enable RDP.  
`Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`   
## Installing Cloudbase-init on Virtual machine
[cloudbase](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi)  
Go through the default settings until you get to the guest startup initialization screen  
![image](https://user-images.githubusercontent.com/70591825/162292020-33741f55-cba4-457f-9487-ed33fcd3c8c1.png)  
## Upload the Image to Openstack
`openstack --insecure image create --public --disk-format raw --container-format bare --file win2k19.raw winserver19`  
![image](https://user-images.githubusercontent.com/70591825/162289654-a28daadc-7ea7-4add-a379-0e982fd0a02b.png)  
Select both check boxes and finish install  

## Setting up the instance on OpenStack
`openstack --insecure server create --flavor sys350winserver --image winserver19 --network sys350 --key-name sys350 --min 1 --max 1 sys350-winserv19`  
`openstack --inseure server add floating ip sys350-winserv19 10.20.20.88`  
`openstack --insecure server add floating ip sys350-winserv19 10.20.20.88`  
`openstack --insecure server add security group sys350-winserv19 sys350-security`  

## Getting the password for the server
`nova --insecure get-password "instance-name" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey keys/key.pem`  
## Connecting to the Virtual Machine
For this we used Remmina
> `sudo apt install remmina`  
![image](https://user-images.githubusercontent.com/70591825/162293849-609d73b4-e30c-4927-952d-ed88d7a107bd.png) 
![image](https://user-images.githubusercontent.com/70591825/162294361-d8a52b3a-5740-4f07-9715-5282d6259cde.png)  

# Helpful Guide for creating Window Server Virtual Machine 
https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632
