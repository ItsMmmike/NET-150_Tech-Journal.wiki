## Summary
In this lab we learn how to configure and troubleshoot RIPv2 on a Router using a network topology modeled in Packet Tracer.

***

## Useful Commands/Instructions

### How to configure RIPv2 on a Cisco Router

![image](https://user-images.githubusercontent.com/113321364/229858400-a947f50e-cde5-47cb-ba8f-99ef8224365c.png)

In order to configure RIPv2 on a Router in Packet Tracer, first open a router menu and navigate to the CLI tab:
1. Hit `Enter`
2. `enable`
3. `configure terminal`
4. `router rip`
5. `version 2`

### How to configure RIP to advertise your networks (CLI Method)
Open the router menu and navigate to the CLI tab:
1. Hit `Enter`
2. `enable`
3. `configure terminal`
4. `router rip`
5. `network <NET_ID of Network>`

>** Note: If using classless subnetting, we need to configure RIPv2 before we configure RIP networking as RIPv1 only supports networks with classful subnetting.

### How to view the current routing table on a Cisco Router 

![image](https://user-images.githubusercontent.com/113321364/229857698-fbd1da18-5a11-4aff-a7c2-dc33a218576f.png)

To view the current routing table on Cisco Router, first go to the Router's CLI:
1. Press `Enter` to start the CLI interface
2. `enable` (enters Exec mode)
3. `show ip route`

(info on using the `show ip route` command here)

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)