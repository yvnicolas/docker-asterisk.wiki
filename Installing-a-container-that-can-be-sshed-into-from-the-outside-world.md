_This page is partially outdated.   
First of all, most of the time, you should consider using `docker exec` from the host machine to access the innerside container.  
If you still want to access the container by sshing into a specific port of your host, this still works. Not sure your really want to do that.  
It seems also that Ovh now ships kernels that are docker compatible, so no need anymore to go into the kernel compilation.  
This is kept however as a learning curve I had to follow on using docker..._  

This page gives information and links about what I learned trying to install a docker container that can be sshed into from the outside world on a dedicated server.

I started initially from [the ssh daemon example from the Docker hub documentation](https://docs.docker.com/examples/running_ssh_service/)

First set of trouble. Found out through this that my problem cause was that I was running on a OVH - Kimsufi dedicated server whith a non docker compatible linux kernel. [Followed this french tutorial ](http://blog.blaisethirard.com/creer-des-serveurs-virtuels-debian-7-wheezy-avec-lxc-sur-un-dedie-ovh-kimsufi-2/) on how to change the kernel.

Second set of trouble. When doing the `docker build` docker was not able to access the outside world. This was due to a bad configuration of my iptables rules on the server. Per [Docker netwroking documentation](https://docs.docker.com/articles/networking/), docker should sort out himself all the proper configuration for that. I guess I had screwed up some stuff in the lxc - docker packages installation. I had to do a 

`service docker restart`

to get back to normal mode. To make sure everything is alright, check the FORWARD part of your iptables which should look like this
```
$ iptables -L -v
...
Chain FORWARD (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         
 5875  319K ACCEPT     all  --  docker0 !docker0  anywhere             anywhere            
    0     0 ACCEPT     all  --  docker0 docker0  anywhere             anywhere            
 7222   20M ACCEPT     all  --  any    docker0  anywhere             anywhere             ctstate RELATED,ESTABLISHED
...
```
I was then able to properly start the container

`docker run -d -p 6348:22 --name docker_ssh yves_sshd`

then adding the proper iptables commands to open the port

```
iptables -t filter -A INPUT -p tcp --dport 6348 -j ACCEPT
iptables -t filter -A OUTPUT -p tcp --dport 6348 -j ACCEPT
```

doing an `ssh -p 6348 root@<your host name>` from the outside world gives you access inside your container.
