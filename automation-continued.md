# Reflection
I had a lot of trouble with this lab, I was unable to get the power on and change specs to work for through the script. After multiple hours of troubleshooting and testing, I still could not get it to work. I blame my own pride on this one, instead of reaching out for assistance, I waited until it was too late to submit it on time with the lab completely done. Once I waited, I felt ashamed to submit something unfinished. I attempted to work on it much more over the next week until I found myself in the same spot. All in all my hubris was my downfall.   
  
``` 
def createnew(content):
    destination_host = pchelper.get_obj(content, [vim.HostSystem]) 
    datacenter_name = "SYS350"
    source_pool = destination_host.parent.resourcePool
    datastore_name = "datastore2-super11"
    config = create_config(datastore_name=datastore_name, name="test")

    for child in content.rootFolder.childEntity:
        if child.name == datacenter_name:
            vm_folder = child.vmfolder
        else:
            print("Invalid")

    vm_folder.CreateVM(config, pool=source_pool, host=destination_host)
    
def create_config(datastore_name, name):
    datastore_name = "datastore2-super11"
    guest="otherGuest"
    annotation="Sample"
    config = vim.vm.configSpec()
    config.annotation = annotation
    config.memoryMB = int(input("Enter in your desired memory: "))
    config.guestID = guest
    config.name = name
    config.numCPUs = int(input("Enter in your desired CPUs: "))
    files = vim.vm.FileInfo()
    files.vmPathName = "["+datastore_name+"]"
    return config

def obj(content, getAllVms):
    filter = input("Please Enter a VM Name: ")
    obj = {}
    container = content.viewManager.CreateContainerView(content.rootFolder, [vim.VirtualMachine], True)
    for managed_object_ref in container.view:
        if managed_object_ref.name == filter:
            obj.update({managed_object_ref: managed_object_ref.name})
        elif filter == "":
            print("VM Not found")
            change_specs(content)
    getAllVms = obj

def change_specs(content, getAllVms):
    change = input("Please enter what you want to change: ")
    print("Make sure the VM is powered off!")
    if change == "CPU":
        obj(content)
        vm_cpus = int(input("Enter a new amount of CPUs: "))
        for vm in getAllVms:
            vim.vm.ConfigSpec(numCPUs = vm_cpus)
    elif change == "Name" :
        obj(content)
        vm_name = input("Enter a new name: ")
        for vm in getAllVms:
            vim.vm.ConfigSpec(name = vm_name)
    elif change == "Memory":
        obj(content)
        vm_mem = int(input("Enter a new amount of memory: "))
        for vm in getAllVms:
            vim.vm.ConfigSpec(memoryMB = vm_mem)
    else:
        print("Option not valid! \n Please try CPU, Name, or Memory") ```