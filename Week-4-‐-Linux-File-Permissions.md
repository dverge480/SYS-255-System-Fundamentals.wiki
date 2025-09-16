### Lab


groupadd Marketing

groupadd Management

#### Creating users

useradd -m Alice 

useradd -m Bob 

useradd -m Charlie 

#### Adding users to groups

usermod -aG Marketing Bob 

usermod -aG Marketing Charlie 

usermod -aG Management Alice 

#### Creating directories

mkdir /marketing

mkdir /management

#### Set up permissions accordingly

chown :Marketing /marketing

chown :Management /management



#### Assinging Permissions via Numerical Values

7 = rwx

6 = rw-

5 = r-x

4 = r--

0 = ---

chmod 770 /marketing

chmod 770 /management

<img width="365" height="199" alt="image" src="https://github.com/user-attachments/assets/0762ea1d-532b-49f1-b64d-853a6d77cec2" />


touch /marketing/newproducts.txt


#### Set group ownership to Marketing
chown :Marketing /marketing/newproducts.txt


#### Give read-only to group, write to Charlie only
chmod 640 /marketing/newproducts.txt   # Owner: rw-, Group: r--, Others: ---


#### Makes Charlie the file owner so only he can edit
chown Charlie /marketing/newproducts.txt



<img width="449" height="48" alt="image" src="https://github.com/user-attachments/assets/b8632ba9-4980-4c7f-96f3-285cf78f5a2f" />


Repeat this but for the Management group and files. After this, the assignment is complete, and permissions have been properly assigned.


Verification:

<img width="422" height="137" alt="image" src="https://github.com/user-attachments/assets/a9cc54b5-09c9-4388-8e67-b19a28bae15e" />
