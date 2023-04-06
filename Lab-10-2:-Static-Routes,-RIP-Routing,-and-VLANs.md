## Summary
The purpose of this lab is to become more familiar with using and configuring static routing and RIP as well as learning how to use and implement VLANs on a network.

***

## Useful Commands/Instructions

### Screenshot of My Completed Network Diagram

![image](https://user-images.githubusercontent.com/113321364/230267183-ed0a2481-6162-45f8-9230-e791eac17a5a.png)


### How to Configure VLANs in Packet Tracer
A VLAN (Virtual LAN) is useful as it allows us to assign the network ports on a switch into multiple separate logical networks. In Packet Tracer, VLANs can be configured either using the GUI menu or through the switch's CLI.

![image](https://user-images.githubusercontent.com/113321364/230269984-f6ca767d-20f2-41b0-8d16-88139198e250.png)

**GUI Method:**
1. Select a switch and navigate to the `Config` tab
2. Under `Config`, select `VLAN Database`
3. In VLAN Configuration, input a VLAN Name and Number 
4. Click "Add" to create a new VLAN
** (Be sure not to assign a pre-existing VLAN number as shown in the VLAN table below)

**CLI Method:**
1. Press `Enter` (enters the switch interface)
2. `enable` 
3. `configure terminal`
4. `vlan <VLAN_ID_Here>` (**This command is used to create/select a VLAN. This should be a number between 1-4096)
5. `name <Name_of_VLAN_Here>` (Used to name the selected VLAN)

### How to assign a port to a VLAN
Once a VLAN is created, we can then assign interface ports to a particular VLAN.

![image](https://user-images.githubusercontent.com/113321364/230269364-9c728fba-fa91-4f2d-83c2-e1d9f2906ed9.png)

**GUI Method:**
1. Under `Config`, select an Interface Port
2. Navigate to the Port Interface menu
3. Select the drop down menu next to VLAN and choose a VLAN to assign to the port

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

### How to enable routing between routers using static routing and RIP routing
In order to establish a connection between routers using static routing and RIP routing, static routes must be set on the RIP routers to enable packets to be routed to the networks using static routing.

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)