# Active Directory and DNS

### Lab 

- Set the network device to the LAN
Configure the following:

IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 
DNS 10.0.5.2
Discoverable option.  If a dialog shows up, select Yes for those systems on your LAN.

Time should be set to UTC-5:00 Eastern Time (US & Canada)
Computer name:  ad01-yourname (make sure you get this right). 

### Installing the ADDS Role

Open Server Manager.  From the Manage menu, Select Add Roles and Features

<img width="419" height="112" alt="{82EF1D96-3871-4FC2-BFF7-B4C0CF0A7F45}" src="https://github.com/user-attachments/assets/c161e40e-9d16-4c99-9d5c-76e340ffe851" />

Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services:

<img width="627" height="440" alt="{B250F13E-3F6E-428F-8151-03FE355AEBF4}" src="https://github.com/user-attachments/assets/8b11830c-c86e-4a4d-bd62-66080889fae8" />

Choose the restart destination server option, and select yes on the confirmation dialog.  

After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.

<img width="345" height="157" alt="{9AA2CE67-FFC9-440D-A992-2E30BFA6DA53}" src="https://github.com/user-attachments/assets/b94c7a38-d9de-4337-af53-bafda6e404a3" />


We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name.


<img width="612" height="239" alt="{B01B587D-E582-4D7B-9874-3C5EEEBA2843}" src="https://github.com/user-attachments/assets/5df5f443-3e44-4c77-a133-03a1e65b6a95" />

Enter a DSRM password.  This password is used to recover the directory in case of error.

### DNS Error

Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators.

### DNS Config

Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu


<img width="592" height="182" alt="{88BBC97D-2AD6-4384-B647-50781C7736D3}" src="https://github.com/user-attachments/assets/1dc38959-c727-42c6-90d1-cc0bd60652aa" />


<img width="318" height="236" alt="{E56AF56D-1722-4C32-A71A-A98A528EAE4A}" src="https://github.com/user-attachments/assets/53260f9f-625e-4377-9e85-0d7d1fbda5d3" />


You should have an entry for ad01.yourname.  This allows you to ping ad01 by hostname and/or domain name.  We are going to add an entry for fw01

From the DNS Manager, select New Host (A or AAAA name):


<img width="329" height="360" alt="{EDB4C181-3231-4700-BD86-D5BCA926CC34}" src="https://github.com/user-attachments/assets/8a520314-5298-43da-b589-c106331b7947" />


Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5.

*Click through all the options and leave as default. Click both the ad and fw vm accounts and uncheck the PTR boxes, apply, then re-check, apply.

<img width="611" height="427" alt="{D89BE445-3EA5-4317-882A-D26ADE923FB0}" src="https://github.com/user-attachments/assets/628396bd-d283-497d-b313-e180e0c8446e" />

This is what the Reverse Lookup Zone should look like after. (^)


### AD DS Config

Now navigate to the AD DS tab and add a new user:

<img width="836" height="593" alt="{CCBEA82B-5D26-496E-99DA-1A327380CFDB}" src="https://github.com/user-attachments/assets/e28911cb-a987-4761-a93f-241055d57041" />


Set a password and uncheck the option to change password at next login.

*Repeat this process and make a standard account with the same name without admin privledges (don't add to Domain Admins group).


<img width="707" height="434" alt="{31C21844-3E90-4100-842C-E3A58CE4922F}" src="https://github.com/user-attachments/assets/67755196-c7f6-45e5-b884-cd446c222ed7" />


### Preparing wks01 to join yourname.local

Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier.

ping fw01-dylan.dylan.local
ping dylan.local

Both pings should be successful.

### Joining WKS01 to your new domain

Go to where you rename you computer and under the domain field add it to the "dylan" domain.


<img width="839" height="586" alt="{52052538-7BAB-4BC4-BED4-E97B6D728108}" src="https://github.com/user-attachments/assets/03eacbca-9ae8-4634-84ff-a7bd3e08bccc" />


**Restart wks-01 right after


### Terminology and About DNS and Active Directory

Active Directory
- Centralized authentication, meaning it manages logins for users.
- Allows for single sign-on
- Tree: A hierarchy of one or more domains within a forest.
- Forest: A forest is the entire Active Directory environment that contains all domains, users, computers, and resources, and acts as the top-level security boundary in AD.

DNS
- Resolves human readable names (hostnames) to IP addresses,
- Related to Active Directory heavily because DNS allows servers to find domain controllers and other services.
