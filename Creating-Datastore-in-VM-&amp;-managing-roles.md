# Reflection
I had trouble connecting to the smb server on Ubuntu, trying to install packages and update thunar, gvfs-bin, and others did not work. I ended up working around by connecting through our AD machine on Windows Server 2019.  
`thunar smb://192.168.3.10`  Did not work
## Creating a datastore
* On the datacenter, right click and select storage >  new datastore
* Select NFS 
* ![NFS](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/nfs_datastore.PNG)
* In this case we will want to select version 3
* ![NFS Version](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/nfs_version.PNG)
* The name and configuration will be the most important part, if you have a folder and nas set up, you will want to direct the datastore there. For example, we are using `/volume/super11/` for the folder and `192.168.3.10` for the server
* ![NFS Config](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/nfs_example_info.PNG)
* Next you will want to establish the datacenter it is communicating with
* ![Datacenter](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/nfs_datacenter.PNG)
* Now you should be all set to finish and be set up with a new datastore!
## Managing permissions in vSphere
* Go to Administration > roles > select the role you would like to configure
![Roles](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/finding_role.PNG)
* In our example we cloned a role by pressing clone and changing the name
* You can press edit and find a menu like this to edit the permissions for that particular role
* ![Editing role](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/4e4e43e8006f91f381a27995955823112596baed/editing_role.PNG)