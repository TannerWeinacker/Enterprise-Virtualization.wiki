# Reflection
Installing xUbuntu was a pain for this lab. After some careful consideration and testing, I think the problem comes down to the monitors we were using. By default I do not think ubuntu was able to scale to the resolution of the monitor thus producing a black screen. I came to this conclusion because I tested booting into safe mode and using safe graphics, and the setup screen and eventually ubuntu appeared with no issues. When it came to installing open stack, it was a simple 5 commands or so. No issues and was quick to install. 
## OpenStack commands
Install open stack using `sudo snap install microstack --devmode --beta`  
To check the install completely correctly, run the command `snap list microstack`  
You should see an output like this  
![image](https://user-images.githubusercontent.com/70591825/156216823-2535bcd1-ee2a-494d-b37c-4546a6460d9d.png)  
Next you will want to initialize the microstack using `sudo microstack init --auto --control`  
#### Verify the install
Use the command `microstack.openstack image list`  
This get the default image list
#### Connecting to the instance
` microstack launch cirros --name test`  
`ssh -i /home/bojack/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.199`
#### Connecting to the cloud dashboard
`sudo snap get microstack config.credentials.keystone-password`  
This will output a password that you will use to login to the cloud.  
By default the username will be admin  

#### Sources  
https://ubuntu.com/openstack/install