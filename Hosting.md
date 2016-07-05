## Name Cheap
Our domain URL was provided by Namecheap. Their offer is free for a year to any college student. Our domain URL is downingjones.me. However, we are not using namecheap's servers to host our website. Therefore, within domain details, we set the name servers to Digital Ocean's servers.
![](http://i.imgur.com/kMb8iL2.png)

## Digital Ocean		
For Digital Ocean we followed the step by step guide that our TA Aseal Yousuf put up on Canvas discussion pages. Basically we first had to make an account and log in and gave it a name from a url we got from namecheap.com. We access the server by ssh and doing `ssh root@OUR_IP_ADDRESS` and updated our server using `sudo apt­ get update` and `sudo apt ­get upgrade`. We also had to stop the SSH to time out quickly by using go into `/etc/ssh` and modify lines to be `ClientAliveInterval 30` and `ClientAliveCountMax 99999` and we were ready to go.