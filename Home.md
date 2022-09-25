Welcome to the SEC350-Sebastian wiki!

**VYOS 

For adding mutiple adapaters use the ADD NEW DEVICE button and scroll down to the network section

Commands:

Setting host name

configure 

set system host-name fw1-yourname

save 

exit

Setting interfaces

configure 

set interfaces ethernet eth0 description ....

set interfaces ethernet eth0 address (the ip/mask)

set protocols static route 0.0.0.0/0 next hop 10.0.17.2

set system name-server 10.0.17.2


**SYSLOG

Set up connection

Install HTTPD 

RESTART YOUR NETWORK FREQUENTLY

Add ports:  firewall-cmd --zone=public --add-port=55555/tcp --permanent

firewall-cmd --reload

Create conf file in /etc/rsyslog.d/

Remember to restart rsyslog!

user.notice @172.16.50.5 for the conf file


Firewall Commands to know

SET- ZONE, Firewall Name

Most of the time the command starts with SET when setting everything up 

Promote to Configure and exit accordingly 

ALWAYS COMMIT AND SAVE OFTEN

Set services like DNS and RIP afterward 

Ensure the hostname is correct as well forwarding for it all

Show Interfaces
![image](https://user-images.githubusercontent.com/63372239/192164408-0d033e1a-d751-472d-8118-272ed66b5e04.png)

Show firewall name
![image](https://user-images.githubusercontent.com/63372239/192164433-30d68f38-8290-4834-af48-334d4e8a97e5.png)

Show Nat
![image](https://user-images.githubusercontent.com/63372239/192164516-86a8849d-8aa9-43de-a93f-02d7df8c54b1.png)

Show Zone
![image](https://user-images.githubusercontent.com/63372239/192164561-01e0f0cb-5fc7-4056-9753-fb25d647eacb.png)


set firewall name LAN-to-MGMT rule 10 action accept

set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10

set firewall name LAN-to-MGMT rule 10 destination port 514

set firewall name LAN-to-MGMT rule 10 protocol udp

set firewall name LAN-to-MGMT rule 10 description "Allow data to be sent from LAN to log01"

set nat destination description "Port Forwarding HTTP from WAN to Web01"

set nat destination rule 10 destination port 80

set nat destination rule 10 inbound-interface eth0

set nat destination rule 10 protocol TCP

set nat destination rule 10 translation address 172.16.50.3