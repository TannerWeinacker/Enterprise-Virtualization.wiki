# Reflection
In this lab, we were tasked with going through and learning more about open stack! I will be looking at OpenStack Components, Services, Dashboards, Templates, Identities, Multi-tenancy, Network, Instances, and Tearing it down.  
## What is MicroStack?
MicroStack is a micro cloud platform designed for small-scale data center deployments
# Components  
### Overview of components
>  OpenStack Services: expose API endpoints and handle basic cloud functions   
>  OpenStack Dashboard: a web-based user interface  
>  OpenStack Client: Command-line user interface for OpenStack services  
>  SQL Databases: stores various records created by OpenStack services  
>  Message Queues: inter-process communication between various components of OpenStack  
### MicroStack snap
  You are able to run MicroStack without installing the OpenStack Client  
To run microstack and append the OpenStack Client use this command `microstack.openstack server list --all-projects`
To run commands without adding microstack. you will need to create an alias  
`sudo snap alias mcirostack.openstack openstack`  
Now you can run the command `openstack server list --all-projects`
### SQL database
**Get Root user password**  
`sudo snap get microstack config.credentials.mysql-root-password`
**Connect to MySQL interface**
`sudo microstack.mysql -u root -p`
### Message Queue Service
**To interact with the message queue service**  
`sudo microstack.rabbitmqctl list_queues`
### Client
For the client you will need to login to the dashboard and install the RC File  
IMAGE  
* Note: if you have an alias, you will need to get rid of it `sudo snap unalias openstack`

**Now install the client**   
`sudo snap install openstackclients`  
`source ~/Downloads/admin-openrc.sh`
# Services
### List OpenStack Services
`openstack --insecure catalog list`
![InseucreList](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/insecure_catalog_list.PNG)
### List OpenStack User List
`openstack --insecure user list`
![userlist](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/user_list.PNG)
### Other services
> openstack --insecure image list
> openstack --insecure network list
> openstack --insecure hypervisor list
> openstack --insecure volume list (This one might be empty since due to no volumes being created yet)


# Dashboard
### Project Menu
> API Access provides information about API endpoints of OpenStack services.

> Compute provides access to project compute resources, such as instances.

> Volumes provides access to project storage resources, such as persistent block storage volumes.

> Network provides access to project network resources, such as virtual networks.

### Admin Menu
> Overview displays usage metrics across all projects.

> Compute provides access to global compute resources, such as hypervisors.

> Volume provides access to global storage resources, such as volume types.

> Network provides access to global network resources, such as RBAC policies.

> System provides access to global settings, such as quotas.

### Identity menu
>Projects provides access to project accounts.

>Users provides access to user accounts.

>Groups provides access to user groups.

>Roles provides access to user roles.

>Application Credentials provides access to application credentials.

# Managing Images
### Installing through command line
`openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04`
IMage  
Image list command `openstack --insecure image list`
![imagelist](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/image_list_dashboard.PNG)

### Manage images through the OpenStack dashboard
Navigate to Admin -> Compute -> Images and click the Create Image button on the right:  
### Final Output on Dashboard
IMAGE
### Managing Flavors
`openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`
To list all of the flavors `openstack --insecure flavor list`  
![Flavor](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/flavor_create.PNG)

### Managing flavors through dashboard
Navigate to Admin -> Compute -> Flavors and click the Create Flavor button on the right  

# Identities
### Manage domains
**Create a new domain**  
`openstack --insecure domain create --description "My domain" mydomain`  

**Verify domain list**  
`openstack --insecure domain list`  

**Create domain user and role**  
`openstack --insecure user create --domain mydomain --password admin admin`  
`openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin` 

**Enable Multi-Domain Support**  
`sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF  `
>OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True  
>EOF   

**Restart microstack.horizon**  
`sudo snap restart microstack.horizon-uwsgi`

### Managing Roles
`openstack --insecure role create _member_`  
IMAGE  

### Managing Projects
`openstack --insecure project create --domain mydomain myproject `  
`openstack --insecure project list --domain mydomain`  
![Projectlist](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/list_projects.PNG)

### Mange Users and Groups
**User**  
`openstack --insecure user create --domain mydomain --password mypassword myuser`  
![user](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/user_domain_and_role.PNG)

**Groups**  
`openstack --insecure group create --domain mydomain mygroup`  
![Group](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/group_list.PNG)

### Managing Membership and Assignments
**Add user to group**  
`openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser`  

**Add role to group on a project**  
`openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member`

**Assigning Roles**  
`openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member`  
`openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin`   

**Download the myproject RC file**  
Move and Change the filename to admin-openrc.sh  
`mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh`  
Rerun the source command on the RC file, enter in the admin password set (In this tutorial it was set as admin)

### Create a key pair
`openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair`  
`openstack --insecure keypair list`  

### To add a user
* Download the rc while logged into myuser  
`source ~/Downloads/myproject-openrc.sh`

###  Networking
**To Display network topology**  
Projects > Network > Network Topology  

**To create a network**  
`openstack --insecure network create mynetwork`  
List the networks by `openstack --insecure network list`  
![Network](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/network.png)

**To create a subnet**  
`Openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet`  
To list the subnets `openstack --insecure subnet list`   
![subnet](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/subnet.png)


**Manage Routers**  
`openstack --insecure router create myrouter`  
![router](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/router.png)

**Set external network as a gateway**  
`openstack --insecure router set --external-gateway external myrouter`  

** Attach the router to subnet**  
`openstack --insecure router add subnet myrouter mysubnet`  
![Subnet](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/subnet.png)

**Managing floating IPs**  
`openstack --insecure floating ip create external`  
![floatingip](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/floatinIP.png)

**Managing Security Group**  
`openstack --insecure security group create mysecuritygroup`
![securitygroup](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/securitygroup.png)

**Adding a rule**  
`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`  
![grouprule](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/securitygrouprule.png)

### Instances
**Launching an Instance**  
`openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance`  
![instance](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/instance.png)

**Associate Flowing IP**
`IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`  
`openstack --insecure server add floating ip myinstance-1 $IP`

**Attaching Security Group**
`chmod 0400 ~/Downloads/mykeypair.pem`  
`openstack --insecure server add security group myinstance-1 mysecuritygroup`  

`IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`  


`ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP`
![ssh](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/c9d86b6680f72244b7e18e2ab370f116adc7d9de/ssh.png)

**Deleting an instance**  
`openstack --insecure server delete myinstance-2`  

### Teardown
`sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot`
 
### If open stack is having an issue
`sudo systemctl restart snap.microstack.horizon-uwsgi`   
`sudo systemctl restart snap.microstack.*`  