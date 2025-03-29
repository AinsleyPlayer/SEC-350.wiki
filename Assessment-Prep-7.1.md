### Deliverable 1

![image](https://github.com/user-attachments/assets/ef1380d3-f061-4fe9-8d26-32c067738c88)



***

## For future reference - 
* traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
* edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
* nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
* dhcp01.  A LAN based dhcp server running Ubuntu


***
# Requirements:

All systems should have an accurate hostname.
All Linux systems should have a named sudo or administrator user.
The two new ubuntu systems do not have a host firewall enabled, this is ok (for now)
wks1, mgmt01 should be able to surf the internet.
wks1, mgmt01 should be able to navigate to nginx01
mgmt01 should be able to ssh to nginx01
nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh
nginx01 should have a custom web page (practice this on jump)
traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
WKS1 should use dhcp addressing

# Setups of Boxes:

## Travler - 

Network Adapters: 

![image](https://github.com/user-attachments/assets/564e39d1-d86c-4b80-ba98-04ef9e71f4e0)

IP:

![image](https://github.com/user-attachments/assets/c8b33fd1-2d27-4efa-afb3-ecc9df499ef3)

New User:

![image](https://github.com/user-attachments/assets/cbcb63dc-4427-4b7e-a662-08ee2959accd)

Admin:

![image](https://github.com/user-attachments/assets/5390c58c-3d36-4f55-96e7-1599f90bc279)

Rename PC:

![image](https://github.com/user-attachments/assets/28159de8-14f1-40d7-ac6c-54f0121bfb90)


## Edge01 - 

Network Adapters:

![image](https://github.com/user-attachments/assets/b782b312-9ba0-4d7b-a6ae-2071dd215cac)

Configure:

![image](https://github.com/user-attachments/assets/2f7b2e10-29f5-4970-8b2a-d0cd5211011c)


![image](https://github.com/user-attachments/assets/34f60322-0eca-4fd1-814a-755efc6c3185)


## Jump

Network Adapters:

![image](https://github.com/user-attachments/assets/0b879dcb-d37f-447a-b7d6-d6fe65dc634e)


