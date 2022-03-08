# Reflection
In this lab, we were tasked with going through and learning more about open stack! I will be looking at OpenStack Components, Services, Dashboards, Templates, Identities, Multi-tenancy, Network, Instances, and Tearing it down.  
## MicroStack
MicroStack is a micro cloud platform designed for small-scale data center deployments
## Components  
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
## Client
For the client you will need to login to the dashboard and install the RC File  
IMAGE  
* Note: if you have an alias, you will need to get rid of it `sudo snap unalias openstack`

**Now install the client**   
`sudo snap install openstackclients`
