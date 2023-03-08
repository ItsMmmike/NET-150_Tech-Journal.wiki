## Summary
In this lab we use Packet Tracer in order to model a subnetted Class B network in order to learn how to configure a network using VLSM.

***
## Takeaways 
Overall I thought that this lab was helpful in teaching me how to use VLSM as it provided me with a good opportunity to work hands on, and apply my knowledge from class. In the first deliverable of this lab, I found it especially useful to create a subnet table since it allowed me to figure out what IP ranges to assign each subnet and it was helpful as a quick reference as I was implementing the subnets into my network.
Additionally, I found it helpful figuring out how to configure RIPv2 on the Packet Tracer routers as I was not able to properly connect my network since RIPv1 did not support classless subnetting (i.e VLSM).

## Useful Commands/Instructions

### Completed Network Diagram

![image](https://user-images.githubusercontent.com/113321364/223553008-de029465-2c81-42fb-a2c3-a01cee75bba3.png)

### VLSM Subnet Table
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-19d88aba-7fff-7b5a-8471-0301475e3da6"><div dir="ltr" style="margin-left:-47.25pt;" align="left">

Name# | # Hosts | CIDR | Increment | Network Address | First Usable Host Address | Last Usable Host Address | Broadcast Address
-- | -- | -- | -- | -- | -- | -- | --
Sales | 1200 | /21 | 2048 | 172.16.0.0 | 172.16.0.1 | 172.16.7.254 | 172.16.7.255
Manufacturing | 612 | /22 | 1024 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255
Engineering | 31 | /26 | 64 | 172.16.12.0 | 172.16.12.1 | 172.16.12.62 | 172.16.12.63
Accounting | 24 | /27 | 32 | 172.16.12.64 | 172.16.12.65 | 172.16.12.94 | 172.16.12.95
HR | 10 | /28 | 16 | 172.16.12.96 | 172.16.12.97 | 172.16.12.110 | 172.16.12.111
NA-Mumbai | 2 | /30 | 4 | 172.16.12.112 | 172.16.12.113 | 172.16.12.114 | 172.16.12.115

</div></b><!--EndFragment-->
</body>
</html>

### How to install additional SFP Ethernet adapter on a Cisco Router (ISR4331) in Packet Tracer 

![image](https://user-images.githubusercontent.com/113321364/223470668-7394c766-7824-4de8-85b2-3b09007a058f.png)

> 1. On the router, go to the Physical tab
> 2. Turn off router
> 3. Under modules, select the G-Bit interface module (GIC-T Module) and install it onto the bottom SFP interface
> 4. Turn on Router

### How to configure RIPv2 on a Cisco Router using the CLI (also GUI)

![image](https://user-images.githubusercontent.com/113321364/223478454-85f5c1bb-2445-4933-af80-cbcf478111bb.png)


> 1. Under CLI, press enter to access the router's CLI
> 2. enable
> 3. config terminal
> 4. router rip
> 5. version 2 (Changes current RIP version to RIPv2)
> 6. network <Net ID> (IP address of the network to be advertised)
> 7. end (exits terminal)
> 8. enter (enters back to exec mode)
> 9. copy run start (saves current config to NVRAM)
> 10. Power cycle router

** Note RIPv2 is needed for this network since RIPv1 not work with classless subnets used by VLSM. (RIPv1 only handles classful networks ex. /8, /16, /24)


***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)