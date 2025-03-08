# Configuring RW01

Start off by making sure that the box is on the SEC WAN and then powering on the box.

Log into the box using the default credentials.

We will start off by changing the password for the champusr account.

![image](https://github.com/user-attachments/assets/d2d0fa81-3b5c-4043-896a-13d2344e3191)


Add a new user and a password, you can leave the values blank when it asks for Name, etc.

![image](https://github.com/user-attachments/assets/75921faa-5c6b-4be6-a3bb-6a5818ea4cd3)


Add a new sudo user

![image](https://github.com/user-attachments/assets/a2a2a829-313d-468a-b567-8111a86ae05d)


Now we need to add our network connection (refer to the IP assignments)

![image](https://github.com/user-attachments/assets/b9ede1db-582c-4539-bc26-0efbbed0f90c)


![image](https://github.com/user-attachments/assets/8eaf64da-fcd0-4afa-b4f8-7304cbe3193c)


To make sure you are connected, go to the chmplain.edu web page.

### Deliverable 1

![image](https://github.com/user-attachments/assets/cb683922-a239-41d7-b72c-bb5df08624c1)


Success!


***


# Configuring basic routing on FW01


We will now jump over to our FW01 box.

Start off by going into and editing the virtual hardware settings and add a new network adapter. Make sure the three network adapters are WAN, DMZ, and LAN. 

![image](https://github.com/user-attachments/assets/89cbd5af-ab84-45dc-891c-7bdcc71217db)


Power on the box and when it prompts you, use the default credentials to log in.


## Set Hostname 


We are going to change the host name as seen in the image below.

![image](https://github.com/user-attachments/assets/c36608bc-4b8f-40d3-a415-0f278fd9b4b9)


Keep  typing "exit" until you get a login prompt, then log in to configure the box (log in with defaults)

![image](https://github.com/user-attachments/assets/9eece359-f8cf-465a-86eb-23f8ff0a51aa)


## Interface Assignment


We will now start configuring the interfaces

![image](https://github.com/user-attachments/assets/7331874e-4b7e-4e20-9796-333d8113d36f)


Add a description for your interfaces for future ease

![image](https://github.com/user-attachments/assets/5ecee820-5c90-44d2-a380-3f062ee731f7)



Using the same commands, name both eth1 and eth2

![image](https://github.com/user-attachments/assets/0aca64b2-c389-44a8-b0e8-67e1a9e8a432)



Now we are going to configure the IP addresses (refer to the IP assignments)

![image](https://github.com/user-attachments/assets/dc0719b5-d16d-4d9d-be6f-a36ba196631b)

![image](https://github.com/user-attachments/assets/699e2182-219d-4f6f-891a-205e1b73b677)

## Gateway and DNS


Now we will set the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2 so it can interact as it should

![image](https://github.com/user-attachments/assets/a18bc57b-e315-4603-968d-d726c7bc3dfe)


To make sure that everything is functioning, we will ping google.com 

### Deliverable 2

![image](https://github.com/user-attachments/assets/95f6bc54-1bbc-498d-8938-e288a9b8e64b)


Success!


***


# Configuring Web01

Make your way over to your Web01 box, and change your network adapter to DMZ

![image](https://github.com/user-attachments/assets/4fa6a4d2-7002-4114-99c0-e19b31bad3b8)


Now power on the VM and log in with the default username and password

![image](https://github.com/user-attachments/assets/a228d63f-0def-4279-80c0-21423c29b100)


Like we did for the first box, we will add a new user, set hostname, change passwords, etc

![image](https://github.com/user-attachments/assets/45e7a230-d043-44a6-840d-97137445ff99)


We have to set up our IPs, to do this, start off by running the command `nmtui`

![image](https://github.com/user-attachments/assets/fa809384-148f-4a32-b2c0-83f96a6d2648)

Set up all connections as necessary 

![image](https://github.com/user-attachments/assets/cc0e1edb-c845-4a03-972b-f56545210799)


![image](https://github.com/user-attachments/assets/858f8ad3-4e97-4a39-a659-486e06c55fae)


***


# Configuring fw01 for NAT and DNS Forwarding on fw01


Head into fw01 and do the following


![image](https://github.com/user-attachments/assets/4371d973-3925-4c69-9d63-53762c4a5316)


![image](https://github.com/user-attachments/assets/b243ab72-48f9-420a-ba0c-5cbeefb3d56b)



Now with the forwarding set up on web01, you should now be able to ping by IP address, but not hostname yet


### Deliverable 3

![image](https://github.com/user-attachments/assets/c155f2ee-7353-4a5e-b6a3-0dd2581da589)


***

# Configuring fw01 for DNS forwarding

We are going to tell fw1 to forward DNS requests from the DMZ interface

![image](https://github.com/user-attachments/assets/18775001-b4ee-41a3-aeec-65637765a390)

Now you should be able to ping both 8.8.8.8 and google.com

### Deliverable 4

![image](https://github.com/user-attachments/assets/161d0390-c76f-4594-9000-cfdd65da233a)


***

# Configuring log01

We are going to initially put our log server on the DMZ network, & later we will place this server in a segmented area of our network.

![image](https://github.com/user-attachments/assets/d769ecac-eedd-4c9b-ba25-8e33f43b2651)

Log in with default credentials


![image](https://github.com/user-attachments/assets/c6607036-ee42-4d2f-bd32-de7e0eb0d7a0)
 

Configure log01 with an IP address ending in .5.  Make sure log01 is on the DMZ network.

![image](https://github.com/user-attachments/assets/f011f685-9f8a-478b-8ba9-55f2e7a5da7b)


![image](https://github.com/user-attachments/assets/dab622b7-9179-41be-b7fc-147d101375af)


Ensure you have set the hostname of web01 and log01 to web01-yourname and log01-yourname respectively, & create a sudo user on both.

![image](https://github.com/user-attachments/assets/1d1d1134-5aee-40c9-88cd-4928a46297b7)



### Deliverable 5


![image](https://github.com/user-attachments/assets/123eda7e-ef65-4fdf-94e9-6df234f0fbf0)



***


# Configuring httpd on web01 & Configuring firewall on web01


If not already on web01, you can get https with the command `sudo yum install -y httpd`

Then we need to add ports through the firewall


sudo firewall-cmd --permanent --add-port 80/tcp
sudo firewall-cmd --permanent --add-port 443/tcp
sudo firewall-cmd --reload


![image](https://github.com/user-attachments/assets/e9ddfa88-9349-4acb-b8c4-85f9f0c77545)


If it is running, your screen should look like this 

![image](https://github.com/user-attachments/assets/e90db760-a292-4228-a376-43a8c97be875)


***

# Testing httpd on web01 from rw01

rw01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface 

We do this with a static route on rw01

![image](https://github.com/user-attachments/assets/a8da788e-1161-4716-a5a4-f66ca61e0817)


Restart your network through the gui or from a privileged terminal command

![image](https://github.com/user-attachments/assets/b8145f1b-69f2-48b4-b6b4-d63c4a547e59)


So, it turns out that because of the default gateway, we need to add a static route to be able to access the web server


![image](https://github.com/user-attachments/assets/46d3ef2e-f94b-4893-bc41-82975f9331f9)

![image](https://github.com/user-attachments/assets/19ccb19d-18c5-413b-bf72-ca35a6399ca2)


Now we can access the web page


### Deliverable 6 

![image](https://github.com/user-attachments/assets/b525d03b-3d16-4213-9175-4fc5b76551c8)


***

# Configuring rsyslog services on log01

Run the command `systemctl status rsyslog` to make sure it is running on log01

![image](https://github.com/user-attachments/assets/6d413a15-4aef-4a3c-899b-368ca9b3c26e)


On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp.  Uncomment the appropriate lines (see below) and restart the rsyslog service.

Run the command `nano /etc/rsyslog.conf` to be able to edit the file and comment these in

![image](https://github.com/user-attachments/assets/532736d0-cb39-4146-b70b-0dae162a0117)


I then ran the commands we ran earlier in the lab to add port 514 to our firewall


![image](https://github.com/user-attachments/assets/53470840-4881-41cd-b6fd-c03b9dbbc05d)



![image](https://github.com/user-attachments/assets/3e709ed4-36cf-492c-9c38-c89ba23e111b)



Now go into our Web01 box run the command `sudo nano /etc/rsyslog.d/sec350.conf` and add the following to the file, then save it


![image](https://github.com/user-attachments/assets/b793f085-7708-45ca-8fca-5a4895e298e6)



***


# Test rsyslog messaging from web01 to log01

On log01, tail -f the /var/log/messages file

![image](https://github.com/user-attachments/assets/626b8939-cedc-4c27-bff4-0ce89fd615c0)


On web01, use the local logger utility to send a syslog message

![image](https://github.com/user-attachments/assets/51ac41ab-b3f4-4b3f-b946-3179c339010a)


### Deliverable 7

![image](https://github.com/user-attachments/assets/a16fbaf1-a811-4456-aa09-57eed13c81e4)


***

# rw01->SSH->web01->SSH->log01

From rw01, use a SSH session to login to web01, from that SSH session login to log01.

### Deliverable 8

![image](https://github.com/user-attachments/assets/c19e9174-1f95-4a7e-8a39-3efd1c5e373e)


