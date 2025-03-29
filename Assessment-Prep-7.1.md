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


## Edge01 - 

Network Adapters:

![image](https://github.com/user-attachments/assets/b782b312-9ba0-4d7b-a6ae-2071dd215cac)

Configure:

![image](https://github.com/user-attachments/assets/33ce5b13-20a6-4eb1-a434-8d67d7a40f5c)


![image](https://github.com/user-attachments/assets/21aec813-8e99-47d8-a8f7-986069655030)


![image](https://github.com/user-attachments/assets/9b79c22a-7c65-4784-a1b9-e9b0848c898c)


![image](https://github.com/user-attachments/assets/54bc9246-2ca8-4405-8b67-958d68e10e79)

![image](https://github.com/user-attachments/assets/f491b0f6-bee2-41a4-a75c-9daa8b6d8fa0)

(take a snapshot)

## Travler - 

Network Adapters: 

![image](https://github.com/user-attachments/assets/564e39d1-d86c-4b80-ba98-04ef9e71f4e0)

IP:

![image](https://github.com/user-attachments/assets/0ebee583-7b92-4db6-8fc6-c0ccd8062831)

New User:

![image](https://github.com/user-attachments/assets/098f4f2b-cde1-49c9-ac3c-060091f1e7ac)

Admin:

![image](https://github.com/user-attachments/assets/86a9eac2-b2d6-4ee9-863f-698ebca4eccc)

Rename PC:

![image](https://github.com/user-attachments/assets/af4544a8-0509-4911-8fc4-5ca95a6836df)

Then restart your PC and log in with your named user.
(take a snapshot)

## Nginx

Network Adapters:

![image](https://github.com/user-attachments/assets/ba3743b6-0754-4e7b-9799-d8372b7d02c7)
