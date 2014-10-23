This page gives information and links about what I learned trying to install a docker container that can be sshed into from the outside world on a dedicated server.

I started initially from [the ssh daemon example from the Docker hub documentation](https://docs.docker.com/examples/running_ssh_service/)

First set of trouble. Found out through this that my problem cause was that I was running on a OVH - Kimsufi dedicated server whith a non docker compatible linux kernel. Followed this french tutorial on how to change the kernel.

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