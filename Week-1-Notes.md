Lab Network Architecture: 
<img width="692" height="532" alt="image" src="https://github.com/user-attachments/assets/b3c50a65-55a8-47f6-94f0-dfc53accdaa7" />


Access the lab environment through this link: https://prox01.cyber.local/#v1:0:18:4::::::: 

Utilize Viewportal to remote access into your VM. Link: https://viewportal.champlain.edu/portal/webclient/#/launchitems 

My assigned IP for the network is 10.0.17.116

Every VM we create will be on the 10.0.5.0/24 with a default gateway of 10.0.5.2

WAN: 10.0.17.115
LAN: 10.0.5.0/24
- Default Gateway: 10.0.5.2

Hardware tab in ProxMox

For the network device choose the option with your name for the LAN

<img width="1901" height="1052" alt="{5E3F2024-4F2F-4E5C-A048-669F163A2246}" src="https://github.com/user-attachments/assets/da7c4cbf-560c-4348-8a63-0a2a5adf1edf" />

Upon boot of the firewall vm, choose option one on this screen:

<img width="1143" height="626" alt="{728AA7E7-371E-4FD9-8415-534684EA74A5}" src="https://github.com/user-attachments/assets/dd3e7710-b7c3-488c-b947-1aa6bba66e39" />

WAN Mac: BC:24:11:44:0F:0F
LAN Mac: BC:24:11:48:7D:E0

Intel E1000 adapter

<img width="1434" height="51" alt="{A7BC6645-10C2-49CA-9E36-A8723614048B}" src="https://github.com/user-attachments/assets/23d4e179-06f7-4ed9-bf88-08373466e01f" />

The interfaces should match the em0 and em1 interfaces on the firewall VM. Shown here:

<img width="1088" height="112" alt="{C9DB3380-2C61-40EF-83ED-D2721A0CDE6E}" src="https://github.com/user-attachments/assets/c02fdc47-d7c5-407e-b136-3a43e48d1b90" />


Select no for VLAN configuration

em0 is assigned to 10.0.17.116


After the Windows vm desktop is renamed, set the network configuration to the image below:

<img width="269" height="307" alt="image" src="https://github.com/user-attachments/assets/05b8b4da-c412-4eba-b9bf-244394ae9088" />


Navigate to 10.0.5.2 in the browser and configure the settings as follows:

The following are screens where you need to change the default.
Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN
System Wizard: General Information
Hostname: fw1-yourfirstname
Domain: yourfirstname.local
Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"


The workstation is now set up.