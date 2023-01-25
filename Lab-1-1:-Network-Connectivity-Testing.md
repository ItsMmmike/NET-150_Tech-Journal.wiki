## Summary
In this lab, we used Windows command-line tools such as ping, tracert, and nslookup in order to introduce the concepts of IP addresses and hostnames as well as to test the network connectivity of our Windows 10 VM.

***

### VM Config/Initial Setup

![image](https://user-images.githubusercontent.com/113321364/214466985-1c0dbe26-0505-4dd3-ae68-38d419e9d915.png)

1. In VMware Workstation, click the `"VM"` tab
2. In `"VM"`, go to `"Settings"`
3. Select the `Network Adapter` setting
4. Change the network connection from `NAT` to `Bridged` (this allows the VM to get its own unique IP)


## Useful Commands

### ipconfig Command
`ipconfig` is a command that can be used in a Windows command line terminal to view information about your system's network adapter.
This information can include:
> * IPv4/IPv6 Addresses
> * Subnet Mask
> * Default Gateway

The `ipconfig /all` command can display additional information about your network adapter, such as:
> * MAC Address
> * DNS Servers
> * DHCP Servers


### Ping Command

![image](https://user-images.githubusercontent.com/113321364/214468186-c94182dd-e031-48f7-bc35-e9daa0eec8c6.png)

The `ping` command can be used to test the connectivity of a device. This can be done in the command line terminal using `ping <IP/Hostname Here>`

### Traceroute Command
`tracert` is a command line tool that is used to trace the router path between a host system and its destination by sending packets and measuring its delay in transit. This can be helpful for diagnosing/troubleshooting network issues between a system and its destination.

### Nslookup Command
`nslookup` is a command line tool that can be used to query the DNS in order to find the DNS record of a given `hostname` or `IP address`.

***

## Any problems?
One issue I ran into when completing the lab (as of 1/20/23) was that my Win 10 VM was not able to receive an IP address from the DHCP server/router (received an APIPA address) and therefore was unable to connect to the network.

![image](https://user-images.githubusercontent.com/113321364/214210171-758f0ebe-cdcb-480e-9983-25e7affabe47.png)

After discussing with our professor, we determined that there was an issue with the router setup for the computer lab (ran out of IPs for VMs). Our workaround for this issue was to complete the lab using the command line on our host machines.

** **Update:** `Issue was resolved as of 1/24/23, VM can access the network through the bridged network.`
