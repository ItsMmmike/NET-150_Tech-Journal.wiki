## Summary
In this lab we learn how to configure and troubleshoot RIPv2 on a Router using a network topology modeled in Packet Tracer.

***

## Useful Commands/Instructions

### How to configure RIPv2 on a Cisco Router

(pic)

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

(info on using the `show ip route` command here)

***

## Any Problems?