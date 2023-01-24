## Summary
In this lab, we used command-line tools such as ping, tracert, and nslookup in order to introduce the concepts of IP addresses and hostnames as well as to test the network connectivity of our Windows 10 VM.

***

### VM Config/Initial Setup
(picture here)
1. In VMware Workstation, click the `"VM"` tab
2. In `"VM"`, go to `"Settings"`
3. Select the `Network Adapter` setting
4. Change the network connection from `NAT` to `Bridged` (this allows the VM to get its own unique IP)


### Useful Commands
(useful commands and other information here)


### Any problems?
One issue I ran into when completing the lab (as of 1/20/23) was that my Win 10 VM was not able to receive an IP address from the DHCP server/router (received an APIPA address) and therefore was unable to connect to the network.

![image](https://user-images.githubusercontent.com/113321364/214210171-758f0ebe-cdcb-480e-9983-25e7affabe47.png)

After discussing with our professor, we determined that there was an issue with the router setup for the computer lab (ran out of IPs for VMs). Our workaround for this issue was to complete the lab using the command line on our host machines.

**Update:** `Issue was resolved as of 1/24/23, VM can access the network through the bridged network.`

## Todo: (Page - Work In Progress...)

> * Any commands or instructions that you found useful and will need to use again in the future.
> * Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
> * Individual labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)
