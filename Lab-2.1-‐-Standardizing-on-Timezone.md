For this lab we will be standardizing our timezones across all of our systems for consistency and for things to run and communicate smoothly.


# RW01

As shown in the image below, the time zone is set for EST there is no indication of year nor timezone, and if all boxes aren't the same, there will be issues. 
![image](https://github.com/user-attachments/assets/04714fbc-73cb-4ab9-82b4-86c5d75febfd)


To fix this we will run the command `sudo nano /etc/rsyslog.conf` and comment out this line using a #. After commenting it out, save it, then restart syslog with the command `sudo systemctl restart rsyslog`.

![image](https://github.com/user-attachments/assets/45d03873-5da7-4592-8c28-e5a4022efae3)


### Deliverable 1

Now make a new log with the command `logger -t test whattimeisit` and then run the command `sudo cat /var/log/syslog | grep whattimeisit`


![image](https://github.com/user-attachments/assets/73d4727e-c1ce-421c-aada-5e78a561d37f)


We will now do the exact same thing in our web01 and log01 boxes!


# Web01

![image](https://github.com/user-attachments/assets/14c3ba82-2597-43e5-9d5c-9818c421d9f1)

### Deliverable 2

![image](https://github.com/user-attachments/assets/0a919f78-f566-4ec8-ba4e-51f07b01a5e4)


# Log01

![image](https://github.com/user-attachments/assets/11049008-f1fb-4ab5-8cf9-350b617cfe7b)

### Deliverable 3

![image](https://github.com/user-attachments/assets/20671fab-8de5-4756-a0d8-5125900286ba)



### Deliverable 4

Further information on checking and configuring log files : https://sematext.com/blog/ubuntu-logs/
