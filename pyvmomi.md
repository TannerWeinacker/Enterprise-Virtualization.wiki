# Reflection
* There was an immense amount of struggling when creating this script. I have not touched python since my sophomore year of college and I also have never used pyvmomi. Learning the syntax and going through a lab was quite difficult, granted, I did leave this until the weekend to do most of the programming, so that was my fault. In the future, I will make sure to leave myself plenty of time A.K.A starting the script on Tuesdays and working until I fully understand and can submit something I am proud of. This initial submission I am not proud of and I am willing to bet my grade will reflect my feelings. 
## Cloning a git repository
* First you will need to add your public ssh key to GitHub
* Once this is done, you can git clone https://github.com/TannerWeinacker/Enterprise-Virtualization/
* Once the repo is cloned, it will look something like this in the interpreter
![github repo visual](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/409e96b72b50615590087a487b3fcd4df6eef480/git_clone.PNG)
## Using python 3 interactive session
* To get into an interactive session just simply type `python 3`
* This will produce something like >>> and you can then write your code from there to test it out
![Interactive session](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/409e96b72b50615590087a487b3fcd4df6eef480/interactive_session.PNG)
## Writing with pyvmomi
* First we will need to make sure you can log in, for this, you can use the following code
```
def login():   
    vcenter_user = input("Please enter a username: ")
    passw = getpass.getpass()
    s=ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
    si = SmartConnect(host=vcenter_server, user=vcenter_user, pwd=passw, sslContext=s)
    return 
```
### Grabbing information from current pyvmomi session
```
session = si.content, [vim.HostSystem]
            for session in si.content.sessionManager.sessionList:
                print(
                    "username = {0.userName}"
                    "\n ip={0.ipAddress}".format(session)  
                )
```
### Creating a filter for the VMs
```
def vmName(content, vimtype, filter):
    obj = {}
    container = content.viewManager.CreateContainerView(content.rootFolder, vimtype, True)
    for managed_object_ref in container.view:
        if managed_object_ref.name == filter:
            obj.update({managed_object_ref: managed_object_ref.name})
        elif filter == "":
            obj.update({managed_object_ref: managed_object_ref.name})
    return obj
```
#### Getting contents from the  managed_objects
```
  getAllVms = vmName(si.content, [vim.VirtualMachine], filter)
            for vm in getAllVms:
                print("name: ", vm.name)
                print("Memory: ",vm.config.hardware.memoryMB // 1024, "GB")
                print("CPU: ",vm.config.hardware.numCPU)
                print("State: ",vm.guest.guestState)
                print("IP: ",vm.guest.ipAddress)
                print("Full Name: ",vm.config.guestFullName)
```
### Reading from a file
* Opening a file in python is written as follows `open("file.txt", "r")`
* To read a specific file line `print(file1.readline(9))`
* To read a read from a file `print(file1.read)
# Sources
* https://github.com/vmware/pyvmomi-community-samples/tree/master/samples