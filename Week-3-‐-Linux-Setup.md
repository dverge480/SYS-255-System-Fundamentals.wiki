# Linux Setup


### Lab


<img width="620" height="194" alt="image" src="https://github.com/user-attachments/assets/025ae7cd-571b-4dbe-9743-c9964f284008" />


This table shows the network and system configuration values and inputs. The search domain is dylan.local and the hostname will be dhcp01-dylan.


### Network Setup
Using the command "ip addr show" I found that there is no IP address yet assigned. I will use the nmtui app to configure and setup IP services.
- "nmtui" in command line and the following screen should come up


<img width="546" height="441" alt="image" src="https://github.com/user-attachments/assets/b4c0bb59-4dd4-495f-97fb-c99e733cdb8f" />


Follow these steps:
- edit connection
- dns192
- use tab to navigate around and change the IPv4 Configuration field to manual

Add an IP at the following screen

<img width="782" height="452" alt="image" src="https://github.com/user-attachments/assets/c0aa81f9-3bb2-42e6-bfa2-9d6cbdccc633" />


For 10.0.5.3 is the IP. Remember to add the /24 netmask.

<img width="688" height="574" alt="image" src="https://github.com/user-attachments/assets/542b1b67-6b1c-47c4-9d55-dccf83b6feb5" />

After entering the other information this is what it should look like.


When hitting "OK" I ran into this error:

<img width="310" height="257" alt="image" src="https://github.com/user-attachments/assets/e8bdc02c-9c00-4aef-9887-d8921c064340" />


This happened because I ran nmtui without giving it privledges as "sudo nmtui"


### Hostname Setup


From the same place we ended off above, navigate to the start menu for nmtui again:

<img width="331" height="302" alt="image" src="https://github.com/user-attachments/assets/219373bf-079a-4375-a82d-7f40c634b7b8" />

Set the hostname to dhcp01-dylan



### System Setup

I will start other configurations by adding my new user to the wheel group.

<img width="582" height="266" alt="image" src="https://github.com/user-attachments/assets/b661c2cd-d7c7-4b62-9d89-3e2ecc3f4325" />


Use the commands in the screenshot to add a user to wheel from champuser.

### DNS/AD

Set up this machine on the DNS server in Active Directory following the "DNS Config" section steps here: https://github.com/dverge480/SYS-255-System-Fundamentals/wiki/Week-2-%E2%80%90-ADDS



### 3 New Commands
bat - cat but with syntax highlighting
history -c - clears the bash history
exa - a modern replacement that serves the same function as ls
