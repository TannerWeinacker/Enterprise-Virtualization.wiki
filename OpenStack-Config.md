# Relfection
For this week, we needed to set up our environment. The items in our environment included a router, subnet, two instances, and a project. The only challenge I had in this lab was pinging google after deploying an image. I was able to upload and image, create and deploy an instance with zero issues.  
## IP Forwarding
`sysctl net.ipv4.ip_forward = 1`  
![image](https://user-images.githubusercontent.com/70591825/161394576-971eaeac-cdd1-413b-8fb7-a14787fa2277.png)  
 
## Configuring a network to a project
`openstack --insecure network create 'networkname' --project 'projectname'`
## Create a new keypair called sys350
`openstack --insecure key-pair create --private-key keys/sys350.pem --type ssh sys350`
## Create a new network called sys350 with the following subnet 172.16.99.0/24
`openstack --insecure network create sys350 --project sys-350`  
`openstack --insecure subnet create --network sys350 --subnet-range 172.16.99.0/24 --allocation-pool start=172.16.99.2,end=172.16.99.200 --dns-nameserver 1.1.1.1 sys350-subnet --project sys-350`  
`openstack --insecure router add subnet sys350-router sys350-subnet`  
## Create a router that connects sys350 with the external network (10.20.20.0/24)  
`openstack --insecure router create sys350-router`  
`openstack --insecure router set --external-gateway external sys350-router`  
Once the router is created and added to the external gateway, the topology will look something like this  
![image](https://user-images.githubusercontent.com/70591825/161394503-075ab21e-d5e6-4815-bf8b-018c931a96ae.png)
## Create a new Security Group for sys350 that allows inbound SSH, ICMP, and RDP.
For this step, I did this through the gui, I had some trouble setting the correct rules when using the command line.  
![image](https://user-images.githubusercontent.com/70591825/161396062-9d49b1ca-5f94-4035-b337-bdfa0ea529c6.png)  

## Create instance
When creating an istance, you may need to source the admin account in the project. _source sys-350.rc_  
`openstack --insecure server create --flavor sys350flavor --image cirros --network sys350 --key-name sys350 --min 1 --max 1 sys350-cirros`  
` openstack --insecure server add floating ip sys350-cirros 10.20.20.64`  
`openstack --insecure server add security group sys350-cirros sys350-security`  
## Floating IP
`openstack --insecure floating ip create external`  
`openstack --insecure server add floating ip name $IP`  
![image](https://user-images.githubusercontent.com/70591825/161394535-935305d9-8362-4465-a38d-a2bc03aae0af.png)
## Restarting microstack
`sudo systemctl restart snap.microstack.*`  


