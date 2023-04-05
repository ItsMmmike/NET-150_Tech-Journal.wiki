## Summary
The purpose of this lab is to become more familiar with using and configuring static routing and RIP as well as learning how to use and implement VLANs on a network.

***

## Useful Commands/Instructions

### How to Configure VLANs in Packet Tracer
A VLAN (Virtual LAN) is useful as it allows us to assign the network ports on a switch into multiple separate logical networks. In Packet Tracer, VLANs can be configured either using the GUI menu or through the switch's CLI.

(pic)
**GUI Method:**
1. Select a switch and navigate to the `Config` tab
2. Under `Config`, select `VLAN Database`
3. To add a new VLAN, input a VLAN Name and Number 
** (Be sure not to assign a pre-existing VLAN number as shown in the VLAN table below)

**CLI Method:**
1. Press `Enter` (enters the switch interface)
2. `enable` 
3. `configure terminal`
4. `vlan <VLAN_ID_Here>` (**This command is used to create/select a VLAN. This should be a number between 1-4096)
5. `name <Name_of_VLAN_Here>` (Used to name the selected VLAN)

### How to assign a port to a VLAN
Once a VLAN is created, we can then assign interface ports to a particular VLAN.

(pic)
**GUI Method:**
1. Under `Config`, select an Interface Port
2. In the Interface Port menu, select the drop down menu next to VLAN and choose a VLAN to assign to the port

**CLI Method:**
1. Press `Enter`
2. `enable`
3. `configure terminal`
4. `interface <Interface_Name_Here>`
5. `switchport access vlan <VLAN_ID_Number>`

### How to view the current VLAN database on a Cisco Switch using the CLI

![image](https://user-images.githubusercontent.com/113321364/230134695-a18296d3-5027-412b-bd4b-dc7a7a625477.png)

1. In the Switch's CLI, press `Enter`
2. `enable`
3. `show vlan`


***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)