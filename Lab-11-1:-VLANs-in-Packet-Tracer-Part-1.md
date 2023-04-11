## Summary
In this lab we configure a model network in Packet Tracer in order to learn the uses and limitations of using VLANs as well as learning how to configure routing between VLANs.

***

## Useful Commands/Instructions

### Screenshot of My Completed Lab Network Diagram Pt. 1

![image](https://user-images.githubusercontent.com/113321364/231076761-e71e74e2-e7e4-46e2-a2c3-e83b969f0782.png)


### How to create VLANs on a switch

![image](https://user-images.githubusercontent.com/113321364/231072021-c13c59a2-521a-458b-8706-6ea981a7f932.png)

CLI Method:
1. Press Enter (enters the switch interface)
2. enable
3. configure terminal
4. vlan <VLAN_ID_Here> (**This command is used to create/select a VLAN. This should be a number between 1-4096)
5. name <Name_of_VLAN_Here> (Used to name the selected VLAN)

> Note: The "show vlan" command can be used in Exec mode to view available ports and VLANs on the switch.

### How to configure an interface as an Access port

![image](https://user-images.githubusercontent.com/113321364/231073737-52920201-a8af-4b03-aaa7-ffe20d40b705.png)

GUI Method:
1. In order to configure an interface as an Access port, first open the switch menu and navigate to the Config tab
2. Select the interface to be configured
3. Select the Port Configuration dropdown and select "Access"

CLI Method:
1. `Enter`
2. `enable`
3. `configure terminal`
4. `interface <Port_Name_Here>`
5. `switchport mode access`

### How to configure an interface as a Trunk port

![image](https://user-images.githubusercontent.com/113321364/231075327-3224716a-3a2a-4be8-8c36-73693a5d0fbf.png)

GUI Method:
1. In order to configure an interface as a Trunk port, first open the switch menu and navigate to the Config tab
2. Select the interface to be configured
3. Select the Port Configuration dropdown and select "Trunk"

CLI Method:
1. `Enter`
2. `enable`
3. `configure terminal`
4. `interface <Port_Name_Here>`
5. `switchport mode access`

### Router on a Stick + Why we use it?
A Router on a Stick (ROAS) is a networking method primarily used to allow multiple VLANs on a switch to communicate with one another. In this configuration, we use a router since each VLAN has its own network and is unable to communicate with one another otherwise. To implement a Router on a Stick, we connect a router to the switch (with VLANs) via a Trunk port in order to allow networking to occur between all VLANs. This works since from the perspective of the router, it sees each VLAN as a separate virtual sub-interface. Each sub-interface is then configured/assigned with an IP address which enables the router to route packets between each VLAN.

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)