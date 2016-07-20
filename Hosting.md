## Digital Ocean
DigitalOcean is a cloud infrastructure provider. As part of the github student pack, our team was able to get $50 of credit, per each team member. DigitalOcean's servers specialize with using only use SSD's for storage no spinning disks. We first decided to go with a $40/month subscription to a server which has 4GB of memory, and 60GB of storage. However, after an incident where one of our team members deleted the whole server by mistake (rm -r /*). Our server admin decided that the machine was overkill for this project. So we decided to downgrade to what is now our current setup, a $20 server which has 2GB memory and 40GB of SSD storage. DigitalOcean provides an amazing interface, their website is interactive in a way that shows their mastery of front end development. <br />		
For setting up the Digital Ocean machine, we followed the step by step guide that our TA Aseal Yousuf put up on Canvas discussion pages. Basically we first had to make an account and log in and gave it a name from a url we got from namecheap.com. We access the server by ssh and doing `ssh root@OUR_IP_ADDRESS` and updated our server using `sudo apt­ get update` and `sudo apt ­get upgrade`. We also had to stop the SSH to time out quickly by using go into `/etc/ssh` and modify lines to be `ClientAliveInterval 30` and `ClientAliveCountMax 99999` and we were ready to go.

## Name Cheap
The domain name was provided from [Namecheap](https://www.namecheap.com/). They offer a one year domain name lease for free with a university email. The domain URL for the website is downingjones.me. However, we are not using namecheap's servers to host our website. Therefore, within domain details, we set the name servers to Digital Ocean's servers.
![](http://i.imgur.com/kMb8iL2.png)


