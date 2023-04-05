## Summary
The purpose of this lab is to become more familiar with using and configuring static routing and RIP as well as learning how to use and implement VLANs on a network.

***

## Useful Commands/Instructions

### How to Configure VLANs in Packet Tracer
A VLAN (Virtual LAN) is useful as it allows us to assign the network ports on a switch into multiple separate logical networks. In Packet Tracer, VLANs can be configured either using the GUI menu or through the switch's CLI.

(pic)
GUI Method:
> 1. Select a switch and navigate to the `Config` tab
> 2. Under `Config`, select `VLAN Database`
> 3. To add a new VLAN, input a VLAN Name and Number 
> ** (Be sure not to assign a pre-existing VLAN number as shown in the VLAN table below)

CLI Method:
> 1. Press `Enter` (enters the switch interface)
> 2. `enable` 
> 3. `configure terminal`
> 4. `vlan <VLAN_ID_Here>` (**This command is used to create/select a VLAN. This should be a number between 1-4096)
> 5. `name <Name_of_VLAN_Here>` (Used to name the selected VLAN)

***

## Any Problems?