### Lab

To disable SSH in Linux, simply go to the SSH service config file and write the "PermitRootLogin" to option no and restart the service.


<img width="291" height="28" alt="{443E61F1-60AD-45FE-9A52-A1DA0747736F}" src="https://github.com/user-attachments/assets/2cf6e2d7-8815-4cfe-b4eb-dd49ea340a02" />



<img width="211" height="83" alt="{940FA7A5-E5F5-4B46-B3A7-A7960B518871}" src="https://github.com/user-attachments/assets/1b2f2d71-ea94-427f-891e-5beaf9d81cef" />


### Verifying through Logs


sudo journalctl -u sshd -n 30 --no-pager 


<img width="805" height="321" alt="{A5D31B7A-A649-4B1C-9142-9D8CC22FAFBC}" src="https://github.com/user-attachments/assets/fc893178-a191-4c4c-83c5-453282baf0bf" />



sudo lastb | head -20



<img width="421" height="148" alt="{61D67B3D-1153-4B8D-B781-27B16BD3FD38}" src="https://github.com/user-attachments/assets/d10122be-ece0-4ec5-8881-ac46fd89f566" />


Using the lab provided log commands:


<img width="522" height="214" alt="{EC6F9024-CB5E-41B8-AF93-49F386EE4DFA}" src="https://github.com/user-attachments/assets/8e81bdd2-d91a-4d1e-951f-082f054bd201" />




