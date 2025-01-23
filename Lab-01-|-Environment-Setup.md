# Lab 1 Environment Setup 


## Introduction

This lab comprised of setting up a small network with Windows 10 and a Pfsense Firewall. In its entirety this lab took around 3 hours to finish (including procrastination)


<img width="677" alt="Screenshot 2025-01-22 at 7 32 03 PM" src="https://github.com/user-attachments/assets/e90b773c-5a17-4555-90f9-2c123954a793" />

The image above is the map of how the network should look and run once fully setup. 

We used two Virtual Machines (VM's) for this lab. One was a FreeBSD VM that was running the Pfsense firewall named fw01-SYS-255-01 and the other was a Windows 10 VM that was used as the "student" connecting on the network named 
wks01-SYS-255-01. 

## Lab Steps

### VM Setup
These first couple of steps were dedicated to making sure that the VM's were connected properly. That included
1. Making sure the firewall had two network adapters, one for WAN and one for LAN
2. Making sure that the Windows 10 VM was running off of the LAN instead of the WAN


### Pfsense Setup
Setting up Pfsense was a relatively new thing for me to learn. As a Digital Forensics major we do not often work with firewalls. 

1. Assigning WAN as the em0 interface and assigning LAN as the em1 interface

     WAN information
          - Upstream Gateway: 10.0.17.2 
          - WAN IP: 10.0.17.104
          - 24 bit subnet mask

     LAN information
          - LAN IP: 10.0.5.2
          - 24 bit subnet mask
          - NO upstream gateway
<img width="900" alt="Screenshot 2025-01-22 at 7 35 55 PM" src="https://github.com/user-attachments/assets/a907cf73-5ce3-4668-bc46-a04290e0bd7c" />


### Windows Setup
Windows setup consisted of changing the computer name, setting the IP address and DNS server

1. Create a new local admin account
<img width="305" alt="Screenshot 2025-01-22 at 7 35 07 PM" src="https://github.com/user-attachments/assets/56c5874a-1d99-4ee5-bb80-671a16360726" />


2. Change network configuration to align with Pfsense settings
<img width="409" alt="Screenshot 2025-01-22 at 7 34 57 PM" src="https://github.com/user-attachments/assets/d0123655-a597-4946-abd0-622cca993495" />


### Pfsense GUI Settings
As the final step once everything is working setting up Pfsense should be relatively easy

1. To navigate to the firewall enter the address of the DNS server
     - First thing you want to do is override the DNS server and unblock private networks from entering via WAN
2. Hostname: wks01-azariya
   Primary DNS: 8.8.8.8
   Secondary DNS: 1.1.1.1
<img width="733" alt="Screenshot 2025-01-22 at 6 31 33 PM" src="https://github.com/user-attachments/assets/b2c1137c-8499-46e4-833f-3178c1893c1e" />


For Lab 01 deliverables look to the Lab document submitted.