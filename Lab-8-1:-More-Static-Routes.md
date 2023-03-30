## Summary
In this lab we use Packet Tracer to learn how to configure static routes between networks.
***

## Useful Commands/Instructions

### Completed Network Diagram

![image](https://user-images.githubusercontent.com/113321364/228961594-6dfea243-a6df-46c0-8fe2-dbbf19d6e7d4.png)

### Completed IP Table

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8a9dfeb6-7fff-d14e-d0ad-9a609aa9122c"><div dir="ltr" style="margin-left:-59.25pt;" align="left">

Name | Network Address | Subnet Mask | Lowest Usable IP | Highest Usable IP | Broadcast Address | IP for Default Router
-- | -- | -- | -- | -- | -- | --
Network 1 | 192.168.0.0/24 | 255.255.255.0 | 192.168.0.1 | 192.168.0.254 | 192.168.0.255 | 192.168.0.1
Network 2 | 192.168.1.0/24 | 255.255.255.0 | 192.168.1.1 | 192.168.1.254 | 192.168.0.255 | 192.168.1.1
Network 3 | 192.168.2.0/24 | 255.255.255.0 | 192.168.2.1 | 192.168.2.254 | 192.168.0.255 | 192.168.2.1
R1-R2 Bridge | 192.168.3.0/30 | 255.255.255.252 | 192.168.3.1 | 192.168.3.2 | 192.168.3.3 | –
R2-R3 Bridge | 192.168.3.4/30 | 255.255.255.252 | 192.168.3.5 | 192.168.3.6 | 192.168.3.7 | –
Test Machine | 192.168.3.8/30 | 255.255.255.252 | 192.168.3.9 | 192.168.3.10 | 192.168.3.11 | 192.168.3.9

</div></b><!--EndFragment-->
</body>
</html>

### How to show the current routing table configuration on a Cisco Router (in Packet Tracer)

![image](https://user-images.githubusercontent.com/113321364/228964363-de9ffa0a-eee3-463a-9d6a-9fffb02a2084.png)

> 1. Select the router and navigate to the CLI menu and enter the following commands below:
> 2. Press `Enter` to enter the switch CLI
> 3. `enable` (Enters Exec Mode)
> 4. `show ip route`

### How to configure static routes on a Cisco Router
(pic)
1.

***

## Any Problems?