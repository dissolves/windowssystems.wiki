Active Directory and Domain Controller

Setting up a 2019 Windows Server and adding an Windows 10 Object. Setting up GPOs

Need:

Windows Server 2019 Dev
Windows 10 Dev
VM Ware

Set up:

Put the machines on the same network we are creating a local domain and makin this server the domain controller so no need to use network adaptors from you original client

Name: DC-DC1
Windows Server IP set up
Give it IP address 172.18.11.2/24
Default Gateway 172.18.11.1
DNS 172.18.11.2

Windows 10 Machine

Name: W10-Machine1
IPaddress 172.18.11.100
Gateway 172.18.11.1
DNS 172.18.11.2

** Start on the Server

Add the AD Domain Service Role

Manage > Add Roles and Features 
- Next 3 times
Click on Active Directory Domain Services
- Next Next Install

Promote The DC-DC1 to a Domain Controller

In server manager click on the Yellow Triangle and then "Promote this Server to a Domain"

On the "Deployment Configuration" page of the Active Directory Domain Services Configuration 

Wizard, click "Add a new forest."

Use "domain1.local" for the domain name

On the "Domain Controller Options" page, leave all the defaults and use the default lab
 
password as the Directory Services Restore Mode password

Click "Next" on the "DNS Options" page

Click "Next" on the "Additional Options" page

Click "Next" on the "Paths" page

On the "Review Options" page, click on the "View script" button

Click the "Next" button

On the "Prerequisites Check" page you should see two warnings, one regarding the default security settings and the other regarding a DNS delegation.  You can safely ignore these warnings

Make sure that there is an "All prerequisite checks passed successfully" tag at the top of the page

Click the "Install" buttons
On the "Installation" page, you will see the two warnings again, and you can again ignore them
After the installation completes, you will see a message saying you are about to be signed out and then the computer will restart
Log back into the computer
You will receive a message saying that "Your password has expired and must be changed"
Click "OK"
Change the password to the default complex lab password
Click "OK"
Click on the "<domain>\administrator link in the lower left of the screen

