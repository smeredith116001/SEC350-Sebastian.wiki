MAKE SURE TO COPY PASTE KEYS OR BE SUPER THROUGH!

Commands for Wireguard:

Before setting up run this command "run generate pki wireguard key-pair install interface wg0"

And then begin setting up the config as listed below 

Then on Travler once Wireguard has been set up open up the new tunnel and create a blank tunnel 

Make sure the interface has the private and public key you made with the tunnel, and then copy the public key 

that you just got from the VYOS command, Then configure the IPs as appropriate 

Here is a sample config from the Lab
![image](https://user-images.githubusercontent.com/63372239/200205554-bea2bec3-319f-4bca-891b-aca22d2c360d.png)


VPN to LAN and LAN to VPN Config
![image](https://user-images.githubusercontent.com/63372239/200205295-7be8d31d-8e00-4503-a8c3-ba3d01069de5.png)

Show Zone for VPN and LAN
![image](https://user-images.githubusercontent.com/63372239/200205340-95276ac3-ec26-4fe7-aed9-9a444e2689bc.png)

RDP:
To enable go onto server management and click on the Remote desktop section, Ensure that you have a privileged 

user and you only allow that user to interact, then add them to the list and enable the function, Ensure that you 

check the box for access control under the setting 

Note from Lab: Make sure the destination port is 3389 and everything else is in the source rule for both VPN-to-LAN and LAN-to-MGMT
