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
## Create a new Security Group for sys350 that allows inbound SSH, ICMP, and RDP.
## Create instance
source sys-350  
`openstack --insecure server create --flavor sys350flavor --image cirros --network sys350 --key-name sys350 --min 1 --max 1 sys350-cirros`  
` openstack --insecure server add floating ip sys350-cirros 10.20.20.64`  
`openstack --insecure server add security group sys350-cirros sys350-security`  
## Floating IP
`openstack --insecure floating ip create external`
`openstack --insecure server add floating ip name $IP`
## IP Forwarding
`sysctl net.ipv4.ip_forward = 1`  

