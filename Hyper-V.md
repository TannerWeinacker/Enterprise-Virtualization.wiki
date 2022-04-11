## Installing Hyper-V
`Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart`  
To se what features are installed  
`Get-WindowsFeature -ComputerName <computer_name>`  
Source: 
https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-the-hyper-v-role-on-windows-server
## Creating a virtual Switch
**External**  
`New-VMSwitch -name ExternalSwitch  -NetAdapterName Ethernet -AllowManagementOS $true`  

**Internal**  
`New-VMSwitch -name InternalSwitch -SwitchType Internal`  

**Private**  
`New-VMSwitch -name PrivateSwitch -SwitchType Private`  

## Creating Nat Network
*Creating New Interface*  
`New-VMSwitch -SwitchName "SwitchName" -SwitchType Internal`  

*Finding the Network interface*  
`Get-NetAdapter` 
![Get-NetAdapter](https://user-images.githubusercontent.com/70591825/162651991-611cd810-0a41-469f-a917-1baff1bdfa70.PNG)
 

*Creating NAT Gateway*  
`New-NetIPAddress -IPAddress _#_ -PrefixLength _0-32_ --InterfaceIndex _#_`  
![image](https://user-images.githubusercontent.com/70591825/162651622-d3a73ad5-bd19-4a7e-9c3f-98468408c5b9.png)

  
*Configuring Network*  
`New-NetNat -Name <NATOutsideName> -InternalIPInterfaceAddressPrefix <NAT subnet prefix>`  
![image](https://user-images.githubusercontent.com/70591825/162651607-03b73e61-db54-46f3-b427-7216795c8a9e.png)

## Configuring Adapters
The main one to look out for is the WAN. When creating an external adapter, you will want to make sure it is on the correct interface.
![image](https://user-images.githubusercontent.com/70591825/162652747-a8288647-9b86-421c-8689-e110fba11fce.png)  
In this example, the correct interface was I210 Connection #2. We can determine that by looking at our connection on the host machine. 
![image](https://user-images.githubusercontent.com/70591825/162652819-88c1c86b-6504-4e58-9b3d-45e12345f84b.png)


## Installing WAC
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-admin-center  
Follow the defaults and you will be all set to go!

## Creating and Configuring PFSense
For this I downloaded an up to date iso. I then went into the hyper-v Manager and created a new VM, gave it a name, selected 'Generation 2', configured the system hardware and connected it to the WAN  
![image](https://user-images.githubusercontent.com/70591825/162652216-2ffae38d-9434-46a5-97f4-9ec99f864734.png)  
After creating the VM, I adjusted the system by adding another network adapter and I connected that to the WAN. I went through and installed it using BIOS.  
![image](https://user-images.githubusercontent.com/70591825/162652315-2c31413c-a4f3-431b-b0fa-263882b12d2e.png)  
Once all of that was done, I Assigned the Interfaces and set their IP addresses.  

## Importing Windows 11
https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/  
This website allowed me to download windows 11 for hyper-v  
Once the file was downloaded, I went to the manager and imported a virtual machine.
![image](https://user-images.githubusercontent.com/70591825/162652511-d42e4fb7-e44e-4350-81c2-b556752db131.png)
At first, I gave it a static IP on the LAN-Interface but, after finishing the setup for pfsense, I used that as a DHCP server and obtained it automatically.



