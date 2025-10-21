### Installing DHCP on the File Server

It is important to note that when installing DHCP, roles will be installed on one VM, while features will be installed on the other. 

Simply use the same process we have used in previous lab to install roles and features, and install the roles related to Remote Management and DHCP services to the file server FS01-dylan. On active directory, be sure to add remote management features and DHCP tools (most importantly). The DHCP manager will not show up without installing that.

From there, simply make a scop in dhcpmgmt.msc and configure the IP addresses to your liking. It is important to fnish setting up all of the settings when prompted with the screen to "set up later".