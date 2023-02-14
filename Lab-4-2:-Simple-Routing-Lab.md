## Summary
In this lab, we use Packet Tracer in order to configure and observe a simple routed network in order to better understand how layer 2 headers change as they pass through a router as well as the role of the default gateway.

***

## Useful Commands/Instructions

### How to set a static IP and Subnet Mask on a workstation in Packet Tracer

![setting ip config in packet tracer](https://user-images.githubusercontent.com/113321364/218621657-4e8e5621-6fe2-45de-bc94-dd30626796bd.png)

> 1. In order to set the IP and Subnet Mask on a workstation in Packet Tracer, first select the device, then select the "config" tab.
> 2. In the "config" tab, navigate to "FastEthernet0".
> 3. Select "Static" under IP Configuration.
> 4. Input the IPv4 Address and the Subnet Mask.

### How to set the gateway address on a workstation in Packet Tracer

![image](https://user-images.githubusercontent.com/113321364/218622943-0cfd4154-50ca-4122-8bfc-048f80132a59.png)

> 1. To set the IP for the Default Gateway on a workstation in Packet Tracer, first select the device, then select the "config" tab.
> 2. Under "config", navigate to the "Settings" tab.
> 3. Input the IPv4 Address of the Default Gateway.


### How to set the IP and subnet mask on different interfaces of a multilayer switch

![image](https://user-images.githubusercontent.com/113321364/218624858-fd7b2382-da24-4744-9731-3942adac01e0.png)

> 1. On the multilayer switch, select the "config" tab.
> 2. Under "config", navigate to the interface you want to configure (In this case, interface fa0/1)
> 3. Input the IPv4 Address and the Subnet Mask.

### How to enter simulation mode in Packet Tracer?

![image](https://user-images.githubusercontent.com/113321364/218649597-09e13b35-54ec-4aa0-9d96-c0e9d1f0557d.png)

In order to enter the simulation mode in Packet Tracer, click on the "Simulation" button on the bottom-right corner of the screen. Alternatively, this mode can also be accessed using the `Shift + s` shortcut. 

### How set which types of packets you want to see in Simulation Mode?

![image](https://user-images.githubusercontent.com/113321364/218651450-179b5588-8c3e-4cb1-9252-e180ca74ecc3.png)

> 1. After opening the simulation panel, you can select the "Show All/None" option to enable or disable all simulated protocols.
> 2. Click on the "Edit Filters" button to open an additional panel allowing you to choose which protocols to view  in Packet Tracer's simulation mode.
> 3. Check or uncheck the protocol options to be viewed in the simulation. (In the example above, we apply a filter to view ICMP packets)

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)