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
IMAGE
### List OpenStack User List
`openstack --insecure user list`
IMAGE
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
IMAGE

### Manage images through the OpenStack dashboard
Navigate to Admin -> Compute -> Images and click the Create Image button on the right:  
### Final Output on Dashboard
IMAGE
### Managing Flavors
`openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`
To list all of the flavors `openstack --insecure flavor list`  
IMGAE  

### Managing flavors through dashboard
Navigate to Admin -> Compute -> Flavors and click the Create Flavor button on the right  
