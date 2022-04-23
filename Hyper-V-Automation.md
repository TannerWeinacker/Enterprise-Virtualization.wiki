# Reflection
Comparing Hyper-v to our previous experience with pyvmomi, I personally like Hyper-V better. I think it is a little more intuitive and overall just flows better.

## Create new VM
`New-VM -Name <Name> -MemoryStartupBytes <Memory> -BootDevice <BootDevice> -VHDPath <VHDPath> -Path <Path> -Generation <Generation> -Switch <SwitchName>
Start-VM -name`  

## Stop a VM  
`Stop-VM -name <VMName>`

## Start a VM  
`Start-VM -name <VMName>`

## Checkpoint a VM
`Checkpoint-VM -Name <VMName> -SnapshotName snapshot1`

## Switch Network Adapters
`Get-VM sonofubuntu | Get-VMNetworkAdapter | Connect-VMNetworkAdapter -SwitchName (name)`

## Create a linked-clone
`New-VHD -ParentPath F:\WinDev2202Eval.vhd -Path F:\WindowsChild.vhd -Differencing`


