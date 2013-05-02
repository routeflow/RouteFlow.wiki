> This tutorial is incomplete and still being written

This tutorial assumes you've read the [first one](https://github.com/CPqD/RouteFlow/wiki/Tutorial-1:-rftest1) and that you have already executed the `create` script. We will not go into much detail about the basic steps, instead we will focus on configuring a more complex setup with OSPF and using Mininet as a simulation tool.

# Our scenario
We are simulating the following scenario:

![The scenario simulated in rftest2](images/rftest2_scenario.png)

There are four routers (A, B, C and D), each connected to a host. They will route traffic from the different networks in the topology by using OSPF.

The RouteFlow approach to this scenario is given below:

![The RouteFlow approach](images/rftest2.png)

# Configuring the Quagga routers
The basic steps for creating virtual machines were given in the [first tutorial](https://github.com/CPqD/RouteFlow/wiki/Tutorial-1:-rftest1#creating-our-virtual-gateway). The basic steps are the same, so now we will show how to configure Quagga for this new scenario. 

The main difference between the LXC containers in this test from the previous one is that the interfaces configuration is now done through Quagga. The OSPF routing will be managed by the engine as well. We modify some configuration files to fit our scenario:
* daemons: it's where we choose what parts of Quagga we'll be running
* ospfd.conf: OSPF options; here we declare the routed networks and message intervals
* zebra.conf: interface settings; here we declare the interfaces addresses

If you have any doubts, check Quagga's documentation. However, for simple setups, it should be straighforward.

# Running the network

You can run this test in a real network, but it's much easier to do it in a [Mininet](http://mininet.org/) simulated network. Download the pre-built Mininet VM and copy the scripts for our topology:
```
$ cd rftest
$ scp topo-4sw-4host.py mininet@192.168.56.101:/home/mininet/mininet/custom
$ scp ipconf mininet@192.168.56.101:/home/mininet
```

Now start `rftest2`. If you want to see what this script is doing in details, take a look at [`rftest1`](https://github.com/CPqD/RouteFlow/wiki/Tutorial-1:-rftest1). It contains pretty much the same commands.
```
$ sudo ./rftest2
```

Go to the Mininet VM and start the network with:
```
$ sudo mn --custom mininet/custom/topo-4sw-4host.py --topo=rftest2 --controller=remote,ip=[IP],port=6633 --pre=ipconf
```

Be sure to replace [IP] with the address you use to access the Mininet VM.

Give a little time for the route learning to take place, and run:
```
mininet> pingall
```

You should see that all hosts can ping each other.