### Lab

To start the lab, change the hostname and add the "dylan" user to the wheel group. Configure the server with Apache and add it to AD02. 

After that, use getent (instead of nslookup) and ping commands to verify connectivity.

<img width="492" height="41" alt="image" src="https://github.com/user-attachments/assets/b5a33956-0089-4a58-aa9b-885617aa1be9" />

Add the firewall rules

<img width="443" height="229" alt="image" src="https://github.com/user-attachments/assets/7afc0629-9638-48bd-b38d-80ee2e8734e2" />


Restart services if needed and search "web01-dylan/"

<img width="1313" height="637" alt="image" src="https://github.com/user-attachments/assets/7ef7bd6f-7af7-4a9b-9a13-5e2b16dd387a" />


Remove the welcome.conf file referenced in the message, and add a new file to /var/www/html/ called index.html.

sudo rm -f /etc/httpd/conf.d/welcome.conf
sudo nano /var/www/html/index.html

<img width="446" height="146" alt="image" src="https://github.com/user-attachments/assets/6834e16d-e994-4dd3-85e1-0366ac906009" />

Now install php, and work on a script for the page to welcome you in a php way.

<img width="242" height="112" alt="image" src="https://github.com/user-attachments/assets/94a90f50-78c0-46dc-8bf5-7bacd0509418" />

<img width="931" height="320" alt="image" src="https://github.com/user-attachments/assets/4d47b9a7-ab96-4d8a-87e8-169f0d6ca1fc" />



sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd


<img width="504" height="210" alt="image" src="https://github.com/user-attachments/assets/67f90179-debf-4320-895d-01f331b4b13e" />


host ad02.dylan.local
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list

<img width="844" height="243" alt="Screenshot 2025-10-22 211317" src="https://github.com/user-attachments/assets/f5995b8c-57fe-42ba-be07-6d989de7767f" />

