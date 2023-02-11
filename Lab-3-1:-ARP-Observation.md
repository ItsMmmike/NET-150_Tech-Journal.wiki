## Summary
In this lab we analyzed ARP using Wireshark in order to better understand how Layer 2 (MAC) and Layer 3 (IP) work with each other.

***

## Takeaways
My main takeaway for this lab is that ARP can be used to find and translate a device's MAC address to an IP address on the same local network. I would also like to note that when sending a ARP request to a device outside of the LAN, the destination of the request will return as your router or default gateway. The ARP request would continue being sent to routers outside of the network until it either reaches its destination or is dropped.

## Useful Commands/Instructions

### Wireshark (how to use + filters for ARP)

Wireshark is an open-source network protocol analyzer tool that can be used to examine the traffic and packets on a given network. More details for installing Wireshark can be found [here](https://www.wireshark.org/download.html) on their download page (available on Windows, Mac, and Linux).

![image](https://user-images.githubusercontent.com/113321364/218238214-dff1fac2-16b6-431a-a94b-789c73e6ff5d.png)

Once Wireshark has been installed onto your system, we can begin a network analysis by selecting the network interface to be analyzed, then select the blue Wireshark button on the top left to start analyzing network traffic.

![image](https://user-images.githubusercontent.com/113321364/218240957-c150e688-5180-43f8-8ca1-0c75f0e4b903.png)

To stop the analysis, hit the red stop button located in the top left tab. 

![image](https://user-images.githubusercontent.com/113321364/218241006-c7e801e1-6615-48f3-a51b-665fd5ac170b.png)

From here we can analyze our collected packet information or save the analysis data into a pcap file for future use.

![image](https://user-images.githubusercontent.com/113321364/218267177-b5768a4d-dad0-4b18-8dbf-fc3770a84cbc.png)

Once we have collected our packets, we are able to see information such as the packet's source, destination, and protocol. A search filter can be applied to specify results from our capture. We can then select a packet to view more information such as the device's MAC address, protocol, frame data, etc. (This can be seen in the grey tab below)

### Wireshark ARP filter command

![image](https://user-images.githubusercontent.com/113321364/218236646-7192a659-7f30-42b6-a236-b656a859a7a5.png)

In Wireshark, you can use the `arp` filter to limit our analysis to contain only packet results with the arp protocol.

***

### Windows/Linux Commands for clearing the ARP cache

### **Windows:**
To view the current ARP table on a Windows 10 machine, first open a command line terminal, then use the `arp -a` command to view the current list of ARP entries on your system. To delete the current ARP table, we can use the `arp -d` command.

### **Linux:**
To view the ARP cache on kali linux you can use the `arp -a` command to see a list of available ARP entries. In order to delete an ARP entry, first open a terminal window then type `sudo arp -d <ip address here>` in order to delete the specific ARP entry.

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)