## Summary
In this lab we learned how to configure and observe a simple routed network in order to better understand the role of a network router.

***

## Useful Commands/Instructions

### Routing Lab Network Setup

![image](https://user-images.githubusercontent.com/113321364/220513256-4ce7c7b1-c4cb-4a58-a4a5-c90de9add6fa.png)


IP table: (from left to right)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a7c8791f-7fff-b9e7-e6f9-2d04239a5f41"><div dir="ltr" style="margin-left:0pt;" align="left">

Connected Devices | Interface | IP Address/Default Gateways
-- | -- | --
Switch-PT Switch0 | fa0/0 | 192.168.0.1/24
PC-PT PC3 | fa1/0 | 192.168.1.1/24
PC-PT Ping Me | fa2/0 | 192.168.2.1/24
</div></b><!--EndFragment-->
</body>
</html>

In this lab, I configured the IP Addressing Scheme for devices connected to the routers such that there are three separate networks 
Additionally I set the addressing scheme for hosts on each network such that they are 192.168.0.X, where X = 2-254 (range for my Host IPs)

### How to Add Interface Modules to a Packet Tracer Cisco Router

![image](https://user-images.githubusercontent.com/113321364/220662598-86aa8b8a-9300-4fb0-807e-7642c645e289.png)

Using an `Empty PT-Switch/Router` in Packet Tracer, you can install additional modules which can add additional interface ports (such as ethernet ports) and functionality to the device.
> 1. To install a module, first select the device and navigate to the "`Physical`" tab. 
> 2. Once in the Physical Device View, turn off the device using the power switch.
> 3. Under the "`Modules`" tab on the left, select an interface module and drag it into an empty slot on the Router/Switch, starting from right to left. (For this example we are installing the `PT-ROUTER-NM-1CFE` module)
> 4. After installing the module, power on the device using the power switch.


***

## Any Problems?

### Difference between Straight-Through and Crossover Cable connections

![image](https://user-images.githubusercontent.com/113321364/220394037-8a76fa6e-b125-4299-b8e7-51ecf2e2a067.png)

In the initial setup for this lab, I had some difficulty wiring/connecting some of the devices together.
For example, I wasn't able to get a PC to connect to a router using a straight-through cable, however I later found that I was able to get both devices to connect using a crossover cable. Below are the differences and use-case for each cable type:

* Straight-Through Cable - Used to connect devices that are dissimilar (ex. PC to Switch)
* Crossover Cable - Used to connect similiar/like devices together (ex. PC to PC, or PC to Router)

(In this case, ST works when connecting PC>Switch>Router since each device is dissimilar. However when direct connecting PC>Router, they are considered “Like” devices and should be connected using CX)
