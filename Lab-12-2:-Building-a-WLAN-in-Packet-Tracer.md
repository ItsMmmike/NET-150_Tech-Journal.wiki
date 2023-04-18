## Summary
In this lab, we use Packet Tracer in order to learn about WLANs and how to configure a wireless router/wireless network.

***

## Useful Commands/Instructions

### Screenshot of My Completed Network Diagram

![image](https://user-images.githubusercontent.com/113321364/232800753-62ce3267-beff-487a-b9c6-0d377f4da9df.png)

### IP Address Table

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3cf83836-7fff-fedb-0a8e-497addf43f85"><div dir="ltr" style="margin-left:0pt;" align="left">

Device | Interface | IP Address | Subnet Mask | Default Gateway
-- | -- | -- | -- | --
Router | Fa0/0 | 192.168.30.1 | 255.255.255.0 | N/A
Router | Fa0/1 | 192.168.1.1 | 255.255.255.0 | N/A
Laptop1 | NIC | DHCP | 255.255.255.0 | 192.168.0.100
Laptop2 | NIC | DHCP | 255.255.255.0 | 192.168.0.100
Laptop3 | NIC | DHCP | 255.255.255.0 | 192.168.0.100
Wireless Router (WR) Internet | Internet | 192.168.1.100 | 255.255.255.0 | 192.168.1.1
Wireless Router (WR) Internet | LAN | 192.168.0.100 | 255.255.255.0 | 192.168.0.1
Web Server | FE0 | 192.168.30.15 | 255.255.255.0 | 192.168.30.1

</div></b><!--EndFragment-->
</body>
</html>

> ** Note-to-Self: Make sure to configure all IP addresses + router configurations properly! (Using labels and IP Addressing Tables can help)

***

### How to configure a Wireless Router in Packet Tracer

![image](https://user-images.githubusercontent.com/113321364/232810532-374d4661-f913-43d6-952b-45088d195cbc.png)

**Configuring the Internet Connection Type on the Wireless Router**
1. Select the Wireless Router then navigate to the GUI tab.
2. Set `Internet Connection type` to `Static IP`
3. Configure `Internet Connection type` IP addresses according to IP Address Table above.

![image](https://user-images.githubusercontent.com/113321364/232812669-5f706f1c-ddd9-4597-9b59-8d3db3fa27bf.png)

**Configure the Network Setup**
1. Under `Network Setup`, configure the `Router IP` address (this set an IP address for the Wireless Router's LAN address)
2. Enable the DHCP server
3. Click `Save Settings` to save the current network configuration

![image](https://user-images.githubusercontent.com/113321364/232815404-08d615c6-7c90-420b-8441-fcaae01700f8.png)

**Configure Wireless Access and Security Pt 1**
1. In the Wireless Router GUI, navigate to the `Wireless` menu
2. Set the `Network Mode` to "Wireless-N Only"
3. Change the SSID for the Wireless Router
4. Disable SSID Broadcast (limits the visibility of the router's Wi-Fi network)
5. Save Settings

![image](https://user-images.githubusercontent.com/113321364/232817180-53059dc0-7162-43eb-9fa7-18b0ad90c838.png)

**Configure Wireless Access and Security Pt 2**
1. Under the `Wireless` menu, select the `Wireless Security` tab
2. Change the Security Mode from `Disabled` to `WPA2 Personal`
3. Configure a Passphrase for the Wireless Network
4. Save Settings

***

### How to configure a Wireless Client in Packet Tracer

![image](https://user-images.githubusercontent.com/113321364/232822719-213a5da9-d5b1-44bb-8662-72f74ccdd231.png)

1. Select a wireless client device (Laptop1) > Desktop > PC Wireless
2. Click on the `Profiles` tab
3. Select "New" and input a name for the new profile (ex. "Wireless Access")
4. Select `Advanced Setup` and manually enter the SSID of our Wireless Network (This is because we had initially disabled the SSID Broadcast on our Wireless Router, which means that we'll have to manually create a network profile ourselves)
5. Under Network Settings, choose `Obtain network settings automatically (DHCP)`
6. Under Wireless Security, select `WPA2-Personal` for security type
7. Enter the password for the Pre-shared Key
8. After confirming your profile settings, click `Save` then `Connect to Network`
9. Verify Wireless Network Connectivity **(Both `Signal Strength` and `Link Quality` should indicate a strong connection)

You can verify the strength of the wireless connection by looking at the network's Signal Strength and Link Quality.

***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)