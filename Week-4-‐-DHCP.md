### Lab


To begin, I need to disable IE Enhanced Security Configuration. It should be off by default. If not, it is found under the Local Server tab in Server Manager and can be found at this UI:

<img width="616" height="470" alt="{5973D9DD-B784-46D5-BE88-770E6442D37F}" src="https://github.com/user-attachments/assets/e444aab8-67a1-463a-b615-16a06e59b718" />


### Downloading PuTTY
Press Win + R, type iexplore.exe, press Enter.

Navigate to the download page:

<img width="815" height="637" alt="{17AEBF51-3FBB-4354-9D35-F6A1A43F123D}" src="https://github.com/user-attachments/assets/f89599d7-9206-4c43-8591-a0453044fe6e" />


Configure as follows:

<img width="354" height="348" alt="{B1C9446A-EB72-43BD-BD7D-90F74A6E95E7}" src="https://github.com/user-attachments/assets/35fdb5ed-f526-4d8f-8253-320a8e0f2584" />


Login:

<img width="520" height="92" alt="{8354001D-3328-4D53-9137-E16833399411}" src="https://github.com/user-attachments/assets/c23fd3d0-a360-4e3f-ba18-9da279b61ba9" />


### Install DHCP Services

sudo dnf install -y dhcp-server

<img width="517" height="325" alt="{A9449AB8-8107-4BE3-BC57-8685410AA5D6}" src="https://github.com/user-attachments/assets/675779f5-7026-42e9-8cec-5c71912fc379" />


Become root (sudo -i) and execute the following commands in the screenshot below:

<img width="514" height="39" alt="{C93A7D44-098D-464B-94D5-CC61EC57BFF3}" src="https://github.com/user-attachments/assets/7a52dca5-4f8c-4972-aef5-226fc049489e" />


Now enter the following using the tab key to navigate. Do not forget the curly brackets.


<img width="400" height="184" alt="{D5A8A621-066E-4D56-86CC-8D1E568A1052}" src="https://github.com/user-attachments/assets/6d5097c4-9175-457d-a905-afc90b9cd510" />


Restart the DHCP service after these changes. Also remember to enable dhcp to start on boot. "sudo systemctl dhcpd"

<img width="685" height="308" alt="{38E3C339-3BFE-4C5F-966D-C1E37B1ADE1F}" src="https://github.com/user-attachments/assets/9217a153-b076-47e4-80b3-897a2ea9ec0d" />


The default configuration on Rocky is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  We will be using firewalld and the firewall-cmd utility to make this happen.  The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client (not to be confused with dhcp server) and ssh.  We will add the dhcp service (as opposed to its ports).


Execute the following commands in the screenshot:

<img width="681" height="255" alt="{24AE4C02-9BB3-44C7-8697-E795CDFEE171}" src="https://github.com/user-attachments/assets/8879560a-2c73-4e3a-80e5-f2dd7b0270d2" />




### Configuring Workstation Client

Remember: IP address of the DHCP server is 10.0.5.3

Set the IPv4 to configure automatically.

<img width="305" height="349" alt="{4F4232B7-CE19-43FC-BEFD-B0AB9E0C3BD5}" src="https://github.com/user-attachments/assets/7294c4ff-c63a-42f5-a9d9-fc9aa6951ef4" />


Remember to click OK upon exit. 


This setup is now complete. To view logs follow the command in the following screenshot:


<img width="662" height="60" alt="{5BB85045-CA0E-4867-B687-1CD656448590}" src="https://github.com/user-attachments/assets/1506faf9-ebdd-456a-b6f2-9b88c03c1d35" />





### 3 Items Related to DHCP


1. Information about a host in DHCP Discover packets

Information about the host requesting an IP address is easily available in the DHCP Discover packet. I chose to investigate this due to the possibility of a man in the middle scenario where someone could map out the hosts on a network using DHCP Discover packets. Other packets contain info as well, but for the scope to remain specific, I am looking at DHCP Discover packets.


<img width="381" height="61" alt="{FF45C8A2-71ED-4DBC-87AD-7AF72BDF9D32}" src="https://github.com/user-attachments/assets/0c4221c1-0048-4c2a-85e1-fc51a5c74bbf" />


Under the DHCP header in Wireshark, I can see the network adapter/method and the host MAC address, which is sensitive information. This information can tell a packet sniffer (man in the middle) information about the host. Now an attacker could spoof the MAC address.

<img width="388" height="88" alt="{94ACB591-297B-4A4B-9692-413FBAB95B09}" src="https://github.com/user-attachments/assets/3f3b4c05-a91e-43ad-a623-8b1b3366eb38" />

In addition to the previous information, the hostname is provided, so the attacker could figure out where they are on a network or what they are. Judging by the hostname, the attacker would know their IP address and that they are a workstation.



2. Relationship of DHCP compared to DNS and a Router

DHCP gives a device or piece of hardware the information it needs to join a network and get assigned a logical IP address. DNS translates that IP to a name so that it could be recognized by name on a network or as a website. A router works as the middleman and all network traffic that is directed outside of the local network to the Internet passes through the router.


<img width="212" height="124" alt="{169D5A0F-9D31-4A86-AD0B-ADEE1DCE2E8A}" src="https://github.com/user-attachments/assets/22ba4db8-21cd-4407-95d9-fae10c91100d" />


3. Order and Purpose of DHCP Packets

First, the DHCP Discover packet is released, which is the client saying that it needs an IP by broadcasting that to the entire network. It contains the client's MAC address and transaction ID, which is a random, 32-bit number chosen by the DHCP client to match requests and responses within a specific DHCP exchange. Second, The DHCP Offer packet is a response packet from the DHCP server that offers an IP with other information. Third, the DHCP Request packet is sent to say yes to the offer. Fourth, the DHCP ACK packet acknowledges the offer acceptation and confirms the lease.

<img width="530" height="67" alt="{D0CB1EDC-3C14-4789-8118-20BB03E579C4}" src="https://github.com/user-attachments/assets/502215ac-cd03-498f-9da0-671cf65c2a34" />


