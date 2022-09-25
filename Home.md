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
![image](https://user-images.githubusercontent.com/63372239/192164408-0d033e1a-d751-472d-8118-272ed66b5e04.png)
