### Lab

This lab introduces a rocky VM and a Server VM.


### Config and Procedure

First, you will automatically be on the configuration UI by default.

<img width="704" height="373" alt="{9B390B0E-E816-4A53-BD75-561735DC9389}" src="https://github.com/user-attachments/assets/c114410a-ebb5-4787-8662-e966c52666e7" />



Choose Option 2 to change the Computer Name to fs01-dylan
Choose option 8 to change the Network settings to IP 10.0.5.8
- Type 1 for the index for the first option.
<img width="724" height="370" alt="{158C90DD-C1AC-4679-8C57-D537F11967E2}" src="https://github.com/user-attachments/assets/6f44f8f6-6834-4918-9ae5-2f196b38b006" />


- At this screen, Select 1, type S for static IP, and the  configure accordingly.

- Join the File Server to the domain following the config menu, and then on AD do the following.


<img width="440" height="398" alt="image" src="https://github.com/user-attachments/assets/c7f2c382-7d9d-4ae3-b8e6-3774e2231f35" />
Install with these options on FS-01

Then add FS01 to all servers:

<img width="383" height="208" alt="image" src="https://github.com/user-attachments/assets/3c00d9df-4582-405c-b4c6-567c5c828fda" />

Name (CN): fs

Open "Active Directory Users and Computers" in the tools section of the server manager
Click on dylan.local, organizational unit (SYS255 or SYS-255)
Click on SYS255 > right click > new > organizational unit (create one for Groups, Accounts, and Computers)

Create a new Global security group (Sales-Users) in the Groups OU. 
Create two users (Bob and Alice) as standard domain users, in the new SYS255\Users OU
Add Alice to the Sales-Users group


On FS-01 add these features:

<img width="449" height="398" alt="image" src="https://github.com/user-attachments/assets/f05f7a83-166a-424a-a600-85d4d9b5ffc9" />


On FS-01 run: netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes


Create a New Share Under the File Sharing options 
<img width="1623" height="938" alt="image" src="https://github.com/user-attachments/assets/934e99f7-9479-41d2-9d29-07575ad8e2a1" />

Use default options and the SMB-Quick options


For Customized Permissions, assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share.  Remove "Everyone access to the Share".


<img width="1293" height="826" alt="image" src="https://github.com/user-attachments/assets/c22df58e-f9e3-4043-b311-1e6da5ce45ed" />

This is what it should look like (above).


### Creating a Mapped Drive

<img width="1316" height="876" alt="image" src="https://github.com/user-attachments/assets/2a04ffb7-97ce-47a2-b20b-16f12d3d9612" />


Group Policy Management -> Create a GPO and link it here

Right click the policy and edit 

<img width="1207" height="682" alt="image" src="https://github.com/user-attachments/assets/1741fb53-587c-48a9-9bc6-45b91269b567" />

Now create a new mapped drive here following this path:

<img width="1494" height="905" alt="image" src="https://github.com/user-attachments/assets/1b423492-ebfa-4661-a5c6-e9900038aa35" />


Create it with these settings:

<img width="1497" height="884" alt="image" src="https://github.com/user-attachments/assets/f3a0693b-507e-466a-9a23-7703a1d319ec" />


Under properties:
Common

<img width="684" height="575" alt="image" src="https://github.com/user-attachments/assets/3624c0ed-809e-4ce5-8bc2-521e94cd3cf1" />



Item Targeting:

<img width="991" height="662" alt="image" src="https://github.com/user-attachments/assets/5a639c45-672e-4cad-9796-29aa638a4cc6" />




Run gpupdate /force on the AD server and the workstation.


<img width="1625" height="929" alt="image" src="https://github.com/user-attachments/assets/1874eb91-6648-4036-a382-29dada4ac8a2" />

This shows the successfully permitted mapped drive.

gpresult /r on Alice user:


<img width="1476" height="874" alt="image" src="https://github.com/user-attachments/assets/b9b6c8d3-8b8b-437d-9576-bda1c3fb5453" />

