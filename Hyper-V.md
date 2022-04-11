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

*Creating NAT Gateway*  
`New-NetIPAddress -IPAddress _#_ -PrefixLength _0-32_ --InterfaceIndex _#_`  
  
*Configuring Network*  
`New-NetNat -Name <NATOutsideName> -InternalIPInterfaceAddressPrefix <NAT subnet prefix>`  

## Installing WAC
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-admin-center

