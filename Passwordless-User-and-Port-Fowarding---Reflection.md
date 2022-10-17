Port Forwarding

show nat destination rule 10 

description HTTP->WEB01

desination {

port 80

}

inbound-interface eth0

protocol tcp

translation{

address 172.16.50.3

port 80

}



Passwordless User

How it was done: 

On external box like RW01

ssh-keygen -C jump-sebastian -f jump-sebastian

On Ubuntu

adduser --disabled-password sebastian

mkdir /home/sebastian/.ssh

touch /home/sebastian/.ssh/authorized_keys

chown -R sebastian:sebastian /home/sebastian/.ssh

chmod 700 /home/sebastian/.ssh

chmod 600 /home/sebastian/.ssh/authorized_keys

cat sebastian-public-key.txt >> /home/sebastian/.ssh/authorized_keys

echo "PubkeyAuthentication yes" >> /etc/ssh/sshd_config

systemctl restart sshd 


Agent Install

Make sure to use the Wazuh lab as a reference 

https://docs.google.com/document/d/17HQ07zGtupoHth4QGG_HTU6p9JWqcsrAHrc6t0-dJLQ/edit

Need to be sure there is a connection and that you can operate wazuh, This process is the same as the Web01 install so that is your guide here


**Reflection on Lab

The biggest struggles I had were with the passwordless user, Making sure that I am in root or I will get permission denied

sudo -i is your friend here

Make sure there is access between all boxes

KEEP YOUR WAZUH PASSWORD, even if you have a screenshot find a way to change the password once you are logged in 

Wazuh password was troublesome so I need to get a hang of that before the assessment, maybe go through the installation process again


