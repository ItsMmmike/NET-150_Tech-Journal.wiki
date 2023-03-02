## Summary
In this lab, we use Packet Tracer to model a /27 network in order to learn how to configure classful subnetting.

***

## Useful Commands/Instructions

### Completed Network Diagram

![image](https://user-images.githubusercontent.com/113321364/222317841-02ec2670-56c8-4376-a9b7-f8a5165f2674.png)

### Subnetting Table

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-944414b4-7fff-a474-97af-5c2179e02106"><div dir="ltr" style="margin-left:0pt;" align="left">

Label/Hosts | Network ID | Network Broadcast | Usable Range | CIDR
-- | -- | -- | -- | --
Foster (15 Hosts) | 192.168.1.0 | 192.168.1.31 | 1-30 | /27
Joyce (30 Hosts) | 192.168.1.32 | 192.168.1.63 | 33-62 | /27
Skiff (25 Hosts) | 192.168.1.64 | 192.168.1.95 | 65-94 | /27
Foster-Skiff (2 Hosts) | 192.168.1.96 | 192.168.1.127 | 97-126 | /27
Joyce-Skiff (2 Hosts) | 192.168.1.128 | 192.168.1.159 | 129-158 | /27

</div></b><!--EndFragment-->
</body>
</html>

### How to add a serial module to a Cisco router in Packet Tracer:

![image](https://user-images.githubusercontent.com/113321364/222328788-af3f2d07-b90a-41ea-8f13-1ea56b43ce80.png)

> 1. Select the router and navigate to the physical tab
> 2. Turn off router
> 3. Under the Modules tab, select a serial interface (NIM-2T) and add it to an empty slot in the router
> 4. Turn on the router

### How to configure a port on a Cisco router using the CLI:
1. Press `enter` to access the router's CLI
2. `enable`(grants exec privileges)
3. `config terminal` (allows the user to make changes to the terminal configuration
4. `interface <interface here>`
5. `no shutdown` (changes port status to "on")

> Remember that you can use `copy run start` to save the current running config

### Configuring a Serial Connection on a Cisco Router
* In the Config menu, select the Serial interface to be configured
* Set the clock Rate of the two serial router interfaces to be the same (ex. 64000)
* Next Set the IP address and Subnet Mask of the interface
* Navigate to the RIP routing menu and configure RIP to advertise the Net ID of the current network by adding an IP address into the routing table (ex. 192.168.1.0)
* Switch back to the serial interface menu and turn on the port

### How to configure a serial port on a Cisco router using the CLI
1. Press `enter` to access the router's CLI
2. `enable`(grants exec privileges)
3. `config terminal` (allows the user to make changes to the terminal configuration
4. `interface <interface here>`
5. `ip address <IP> <Subnet Mask>` (sets IP address of the current interface)
6. `clock rate <speed>` (sets the clock rate speed of the serial interface)
7. `no shutdown` (changes port status to "on")

### How to configure RIP on a Cisco router
1. Press `enter` to access the router's CLI
2. `enable`
3. 'config terminal`
4. `router rip`
5. `network <Net ID>` (IP address of the network to be advertised)

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)