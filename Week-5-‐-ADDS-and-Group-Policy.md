### Lab

Navigate to the tools tab in AD and select users and computers.

<img width="813" height="442" alt="{214600D5-DABD-4ED7-975F-746E98144996}" src="https://github.com/user-attachments/assets/13cff2ab-b566-42ac-a126-8cd92437ec45" />


Now right click the "dylan.local" domain and select New>Organizational Unit

<img width="844" height="628" alt="{599BBA9E-5F0F-4119-A958-1EF43B23F15F}" src="https://github.com/user-attachments/assets/584dbc3c-7443-4100-bae4-fb2bfed0e851" />

Name it "SYS255" and then right click the new SYS255 folder and add 3 new organizational units within it and name them "Accounts" "Computers" and "Groups" 

<img width="140" height="68" alt="{72607178-67B5-41F2-ADE4-8FFD6BB62494}" src="https://github.com/user-attachments/assets/eedd3f46-03f3-4891-8e61-de82c1476938" />




Within the SYS255\Accounts OU, create users Alice, Bob and Charlie


<img width="726" height="343" alt="{8F384E39-5FBD-4A34-BE9B-BB374C295514}" src="https://github.com/user-attachments/assets/a4b85544-5d01-43ff-8b2a-4b429365b533" />


Drag WKS01 from the yourname.local\Computers Folder to the SYS255\Computers OU. 


<img width="689" height="245" alt="{2669C4AC-A128-4AED-97DD-E81E1D446472}" src="https://github.com/user-attachments/assets/81635cd1-396d-44c2-913a-33e6c5285e19" />



Within the SYS255\Groups OU, add a global security group called custom-desktop with users Alice and Bob (not Charlie) as members.



<img width="704" height="458" alt="{3398344E-970C-4C75-9376-544C1EDED858}" src="https://github.com/user-attachments/assets/f08adea3-18d4-4daa-9574-54c330775af5" />



Now Navigate back to the tools tab and select group policy management.


<img width="278" height="361" alt="{018B8D62-4836-4411-834F-490FE38F6061}" src="https://github.com/user-attachments/assets/42d1d067-a82f-4877-bb74-394679f01bfd" />


Select the SYS255 OU and create a new group policy object (GPO) called sys255-desktop. Once created, right click on the object and select Edit.


<img width="476" height="72" alt="{17CC496D-197B-4534-AE24-CEBA00943E7C}" src="https://github.com/user-attachments/assets/75ba0806-2ec3-4ed1-b66d-644e4d97943f" />



In Security Filtering only have the "Domain Computers" and custom-desktop group there. Remove Authenticated Users from the Security Filter. 

Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny) on Domain Computers


<img width="854" height="593" alt="{40DA7231-6AFE-4A27-A4A7-4B3430DEED27}" src="https://github.com/user-attachments/assets/7dfd49a9-f0de-4540-9a1f-722c12474a32" />



Right click edit the policy.

<img width="363" height="360" alt="{E7E05293-C187-4FB7-9A59-EC4876349220}" src="https://github.com/user-attachments/assets/d679cfa2-f78f-4efa-8440-0ecbb9c9a8a1" />


Follow this tree to edit the Recycle Bin policy:


<img width="614" height="229" alt="{BA52B197-2937-471D-B9CC-B297A0B568E0}" src="https://github.com/user-attachments/assets/8cd65b64-6415-4550-8636-f396c2ef25bd" />



Use this setting:



<img width="615" height="404" alt="{480C6791-BED5-4A08-AC6E-02F94DE5C90A}" src="https://github.com/user-attachments/assets/51bd260f-cf69-4745-b238-a101687e7b7e" />



Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin.
To disable last login, follow this tree and use these settings:


<img width="235" height="90" alt="{DB62D4FE-4554-4E88-86C6-5663B0F2C0E8}" src="https://github.com/user-attachments/assets/226c2254-7e23-493b-b2be-c2499e84d3d2" />


The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users) similar to earlier.  Then edit the policy so that the "Do not display last user name" is enabled.


<img width="625" height="325" alt="{B75E3AA2-71C7-4487-9BE9-2DD1A53985E5}" src="https://github.com/user-attachments/assets/2687b84a-cd64-4354-a04e-02f28a5459e5" />



### Assessment Preparation

Network Structure: https://github.com/dverge480/SYS-255-System-Fundamentals/wiki/Week-1-Notes
10.0.17.X is used for the WAN, do not confuse this with the IPs assigned to the SEC-260 VMS
#### Firewall Information

NET0:

<img width="603" height="181" alt="{331793E5-746D-4579-98E7-9D2A669CE4F2}" src="https://github.com/user-attachments/assets/ced6aea4-6c25-46e3-92db-f9d4e7da168d" />


NET1:

<img width="606" height="180" alt="{0C0ACB67-ABDA-40A8-962D-4AC08B2065F7}" src="https://github.com/user-attachments/assets/3652e7b5-8ec6-4098-98c0-582f70acf7a8" />





<img width="1494" height="58" alt="{21211820-D0CB-4785-AE47-9BC76C944C03}" src="https://github.com/user-attachments/assets/32e79723-f3d8-4630-97f9-487b200714f8" />




<img width="1136" height="631" alt="{6068A379-7340-47F8-9F2A-DF2A7B6D4A36}" src="https://github.com/user-attachments/assets/47446cd3-2a44-4e8a-961b-6652a76a59a4" />


#### Workstation Information

<img width="795" height="410" alt="image" src="https://github.com/user-attachments/assets/245af300-c35e-487d-bf83-8af89beac7d6" />


#### DNS/AD Information


DNS Tree:

<img width="146" height="344" alt="image" src="https://github.com/user-attachments/assets/91d6cabb-c840-4e43-8a50-66beb69417b3" />




<img width="793" height="345" alt="image" src="https://github.com/user-attachments/assets/03be0b80-b96d-4648-954e-70984853aaee" />




<img width="838" height="631" alt="image" src="https://github.com/user-attachments/assets/022f064c-ce49-4271-9ca0-423cb63fafcb" />


<img width="731" height="209" alt="image" src="https://github.com/user-attachments/assets/a46f62f4-0a18-4d21-9966-f17850e83fe8" />



<img width="577" height="638" alt="image" src="https://github.com/user-attachments/assets/04910a5c-3086-4131-9c6d-2d95e73dda84" />



















