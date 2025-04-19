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


### Deliverable 1

Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:
show results of the whoami command
hostname command
ping champlain.edu


![image](https://github.com/user-attachments/assets/8be8a86e-e90c-4ad8-99e4-671dbf9ffc68)


### Deliverable 2

You should also be able to get to your DMZ based web server from WKS01.

![image](https://github.com/user-attachments/assets/0122c421-bab0-4957-a898-301c289751dd)



***


# Step 3: Configure fw-mgmt

The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network (MGMT). You will configure the two interfaces as shown below.


![image](https://github.com/user-attachments/assets/084c7fff-0be4-4a5b-b8ff-a330d4661af0)


Configure your fw-mgmt firewall's hostname with interface descriptions and interface addresses:
eth0:  LAN-172.16.150.3/24
eth1:  MGMT-172.16.200.2/28
NOTE: MGMT is using a /28!

Note that the SEC350-LAN Interface is on 172.16.150.3 (.2 is already used by fw01).  The firewall's SEC350-MGMT interface will be assigned an IP of 172.16.200.2 (FYI: different segment == different subnet).  Don't forget to remove the default dhcp address from eth0.

(Assessment changed my Eth, so I will adjust if needed)

![image](https://github.com/user-attachments/assets/07c4d41b-f288-45e5-91a8-c5be2db06060)


Set the following (refer to Tech Journal):
gateway next-hop (static route) 
name server to your fw01’s LAN interface address (172.16.150.2).  
set dns forwarding such that requests are allowed from your management subnet and management interface.



***


# Step 4: Configure mgmt02

mgmt02 is a windows server, place this on your management segment (check your adapter in center!)

![image](https://github.com/user-attachments/assets/aa30dbae-d130-4a1a-8ecd-e8f772e5cea2)


IP Address:  172.16.200.11
Netmask:  255.255.255.240 (yes this is a /28)
Gateway:  172.16.200.2
DNS:  172.16.200.2

![image](https://github.com/user-attachments/assets/11bb4cd9-c2f8-42bf-8607-600ef2bd909b)

Add a named administrative user and change the hostname.

![image](https://github.com/user-attachments/assets/ffff4b21-a523-429a-9a9d-b4d0201d666c)

![image](https://github.com/user-attachments/assets/926c9a7c-7869-4354-8026-94dd39d0d969)



***


# Step 5: RIP on FW1 and FW-MGMT

Rather than double NAT from MGMT to LAN and LAN to WAN we will implement RIP which will greatly simplify the routing from MGMT to LAN.  It will also increase our visibility for sensors outside of the MGMT network.

We are going to configure fw1 and fw-mgmt in such a way that they know of each other's attached networks.  This should be a refresher from NET150 and NET215 however we will be using vyos and not packet tracer.

On fw01, enable RIP on eth2(LAN) and advertise the DMZ Network


### Deliverable 3

On mgmt02, provide a screenshot similar to the following one


![image](https://github.com/user-attachments/assets/3f6551fb-6169-4e23-a35c-ad11bdd8b26a)



***

# Step 6: Shutdown log01

Say goodbye to your syslog server, if you are done with all previous labs, feel free to turn it off.  We are going to configure a new box called wazuh that will capture security relevant logs from configured systems.


***

# Step7: Configure server wazuh

Wazuh is a new ubuntu server.  Configure it on the SEC350-MGMT network with the following address information.   It may take some time to boot because it's looking for a non-existent dhcp server.

If you've not used netplan yet, welcome (it’s fun)!
(Hints: 
/etc/netplan/00-installer-config.yaml is the config file
When researching, use instructions with “routes:  -to: default ….” instead of Gateway4 (that is deprecated)
sudo netplan apply
IP info
IP: 172.16.200.10/28
Gateway:  172.16.200.2
DNS: 172.16.200.2	
Set hostname: wazuh-yourname



### Deliverable 4:

On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server.


![image](https://github.com/user-attachments/assets/58b14aac-4a6e-42a2-8627-63e9656cfc99)



***



# Step 8: Update client logging configurations

💡fw01 and web01 have stale syslog configurations because we have decommissioned log01.  Remove those log forwarding messages from the vyos syslog configuration and the web01 client configuration.  In the near future, our wazuh agents will forward specific messages (instead of all of them)

On web01, remove your rsyslog dropin configuration from /etc/rsyslog.d
On fw1, remove syslog host 172.16.50.5 setting from configuration (Hint: delete…)

### Deliverable 5:

On mgmt1, provide a screenshot similar to the one below showing:
ssh from mgmt1 on LAN to wazuh on MGMT
another ping to google
traceroute to champlain.edu with 4 hops


![image](https://github.com/user-attachments/assets/1597e013-070b-478c-9fa6-3b500e60ee25)



### Deliverable 6:
 
A screenshot similar to the one below that shows a ping from web01 to wazuh.

![image](https://github.com/user-attachments/assets/f048ad75-89dd-415b-9118-b9f6741e651f)


### Deliverable 7:
 
export the firewall configurations at the end of week 3 for fw-mgmt and fw1.  The following command line will provide the most usable format.  Provide screenshots or links to your firewall configurations in github.

![image](https://github.com/user-attachments/assets/8add6a8a-e866-49b0-bcc4-f56350d75113)

![image](https://github.com/user-attachments/assets/6aa2686a-e7e8-42f1-923c-5ab57b99f110)

