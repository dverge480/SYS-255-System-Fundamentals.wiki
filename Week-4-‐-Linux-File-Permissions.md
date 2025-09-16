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

chown :Marketing /marketing

chown :Management /management


chmod 770 /marketing

chmod 770 /management

