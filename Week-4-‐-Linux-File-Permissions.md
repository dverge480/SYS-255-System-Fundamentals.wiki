### Lab


### Creating Users and Groups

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