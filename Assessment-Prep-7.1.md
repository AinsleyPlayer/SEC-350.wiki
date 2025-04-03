### Deliverable 1

![image](https://github.com/user-attachments/assets/83adbab4-813c-4995-8db8-792cefebc71e)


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


![image](https://github.com/user-attachments/assets/e50df5d1-7dff-4dbf-8a10-c66b637c41f6)
![image](https://github.com/user-attachments/assets/8d4fc89c-1d67-49e7-84ff-54760c6bf5a7)
![image](https://github.com/user-attachments/assets/47446d3c-f2c4-4e32-926b-b639448ff5cc)

***

## Travler - 

Network Adapters: 

![image](https://github.com/user-attachments/assets/564e39d1-d86c-4b80-ba98-04ef9e71f4e0)

IP:

![image](https://github.com/user-attachments/assets/e86b9e01-a3e9-42c8-bfcd-6919e843b29a)

New User:

![image](https://github.com/user-attachments/assets/098f4f2b-cde1-49c9-ac3c-060091f1e7ac)

Admin:

![image](https://github.com/user-attachments/assets/86a9eac2-b2d6-4ee9-863f-698ebca4eccc)

Rename PC:

![image](https://github.com/user-attachments/assets/af4544a8-0509-4911-8fc4-5ca95a6836df)

Then restart your PC and log in with your named user.
(take a snapshot)



***

## Nginx

Network Adapters:

![image](https://github.com/user-attachments/assets/ba3743b6-0754-4e7b-9799-d8372b7d02c7)


Configure:

Run the command `cd /etc/netplan` then `sudo nano 00-installer-config.yaml` to edit the file we need to configure.

Change the file from this 

![image](https://github.com/user-attachments/assets/6504449c-58d0-4c11-91b9-700c49787eb2)

To this

![image](https://github.com/user-attachments/assets/e0ad3b09-fee1-40b7-beb6-7f38f6c32905)

Then Ctrl+S and Ctrl+X

Then run the command `sudo netplan apply`

Change hostname and make user:

![image](https://github.com/user-attachments/assets/8fad76c2-cdd9-4166-8580-6ad1cd6eb337)

Let all the defults be used for user information

![image](https://github.com/user-attachments/assets/599c44ae-2c98-4398-9048-7399e48bc01f)

![image](https://github.com/user-attachments/assets/0196dbeb-511c-4565-afc0-42d82c6dbe48)

Also run the command `sudo passed ainsley` and change your password


Log in with named user:

![image](https://github.com/user-attachments/assets/3a3d21d7-8635-495a-815e-6bb39b7ba490)


Install Nginx:

![image](https://github.com/user-attachments/assets/3d5a63e3-178e-445d-ac29-748ece042385)

![image](https://github.com/user-attachments/assets/4394d72a-9432-4055-bf68-0ebb75dacff7)

![image](https://github.com/user-attachments/assets/238ebf43-1c5f-44bd-b4a6-3b0651ef82c5)



![image](https://github.com/user-attachments/assets/0ade8139-6eba-40a4-9f4e-e852a938028e)


Web Server:

![image](https://github.com/user-attachments/assets/aa1bdf03-eaa9-4852-bb7c-54de187a2bd7)

![image](https://github.com/user-attachments/assets/312ebf3f-3beb-45e5-bdfe-d18f8213fe7d)

Then Ctrl+S and Ctrl+X, followed by running the command `sudo systemctl restart nginx`


***

## DHCP

Network Adapters:

![image](https://github.com/user-attachments/assets/edce1a8c-de45-450b-86fa-35ae64a2be56)


Configure:

Run the command `cd /etc/netplan` then `sudo nano 00-installer-config.yaml` to edit the file we need to configure.

Change the file to this

![image](https://github.com/user-attachments/assets/ab7fbcb3-f91d-416e-8be7-7e94d744480b)

Then run the command `sudo netplan apply`


Users and Names:

![image](https://github.com/user-attachments/assets/83d43092-cce3-4588-aa1e-473fb151571b)


DHCP Instillation:

![image](https://github.com/user-attachments/assets/8da1110a-c959-4ba7-bd1f-bc6fd46a0211)

![image](https://github.com/user-attachments/assets/4ab6f413-6fd1-4368-aeaf-b6213afaf39a)

![image](https://github.com/user-attachments/assets/6c5e37c8-df52-4465-b054-0ab33797361f)

![image](https://github.com/user-attachments/assets/b2dbe1ae-7544-4670-b0b7-c8444b9fdbdf)

