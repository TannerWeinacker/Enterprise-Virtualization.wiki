# Reflection
* I had trouble connecting to the smb server on Ubuntu
## Creating a datastore
* On the datacenter, right click and select storage >  new datastore
* Select NFS 
* IMage
* In this case we will want to select version 3
* IMAGE
* The name and configuration will be the most important part, if you have a folder and nas set up, you will want to direct the datastore there. For example, we are using `/volume/super11/` for the folder and `192.168.3.10` for the server
* IMAGE
* Next you will want to establish the datacenter it is communicating with
* IMAGE
* Now you should be all set to finish and be set up with a new datastore!
## Managing permissions in vSphere
* Go to Administration > roles > select the role you would like to configure
* In our example we cloned a role by pressing clone and changing the name
* You can press edit and find a menu like this to edit the permissions for that particular role
* IMAGE 