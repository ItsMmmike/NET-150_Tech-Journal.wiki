## Summary
In this lab we configure a model network in Packet Tracer in order to learn the uses and limitations of using VLANs as well as learning how to configure inter-VLAN routing on a multilayer switch and how to implement a Router on a Stick (ROAS).

***

## Useful Commands/Instructions

### Screenshot of My Completed Lab Network Diagram Pt. 2

![image](https://user-images.githubusercontent.com/113321364/231198761-cfb8f28e-8b4e-40f5-8a75-f7452b5c9c7c.png)

### How to Configure a Router on a Stick

![image](https://user-images.githubusercontent.com/113321364/231221642-32db8b26-f579-4f5f-92d1-ac6de66d58dc.png)

1. To configure a Router on a Stick (ROAS), first connect a router to an existing VLAN configured Switch via a Trunk Port.
2. Then on both the router and switch define any necessary VLANs in the VLAN Database

***

## Any Problems?

### How to Remove the Configuration Native for a VLAN Sub-interface (**Fix for Lab Misconfiguration) 
The original configuration for the router Sub-interface was set for native VLAN traffic. This means all untagged/non-native VLAN traffic will be dropped which prevents some VLAN workstations from being able to communicate with one another. The fix below removes the VLAN configuration for one of the affected router sub-interfaces and reconfigures it without the native setting. (Also remember to reconfigure the IP address after resetting the sub-interface).

![image](https://user-images.githubusercontent.com/113321364/231203965-36319d9f-cbeb-43be-8693-e617bfaadaaa.png)

> 1. First navigate to the router CLI interface
> 2. `Enter`
> 3. `enable`
> 4. `config t`
> 5. `interface <sub_interface_name, ex. fa0/0.10>`
> 6. `encapsulation dot1Q 10`
> 7. `ip address <interface_IP_address> <subnet_mask>`
