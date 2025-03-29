# Step 1: Configure WKS01
This system will be a Windows 10 VM that represents a typical client in our internal LAN (SEC-350-LAN).  You should have set the LAN interface on FW1 last week.

Create a named user and add them to the local administrators group.  Change the hostname to wks01-yourname.  Reboot as necessary.


IP Address:  172.16.150.50
Netmask:  255.255.255.0
Gateway:  172.16.150.2
DNS:  172.16.150.2

# Step 2: Update fw01 - LAN Configuration
In week 1 you created a NAT source rule 10 for the DMZ.   In week 2, you created a new NAT source rule 20 for the LAN.  

In this lab, create a source rule 30 for NAT FROM MGMT to WAN. Refer to your previous lab or better yet, your tech journal for the correct vyOS syntax.


