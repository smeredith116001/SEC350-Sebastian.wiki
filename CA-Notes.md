FIREWALL RULES FOR LAN-TO-MGMT
![image](https://user-images.githubusercontent.com/63372239/201830503-bcefab84-3571-4f6d-99e3-61e60099cf40.png)

Second Part 

![image](https://user-images.githubusercontent.com/63372239/201830561-6606234b-5d73-447d-99fe-3d9dd874019d.png)

Third Part

![image](https://user-images.githubusercontent.com/63372239/201830756-c03390eb-0ced-4611-9f1b-f69f91a97d70.png)

Fourth Part 

![image](https://user-images.githubusercontent.com/63372239/201830830-db277cfa-cf73-42b4-8b3d-ebcd549969ad.png)
 

INSTALLING EASY-RSA

sudo yum update

sudo yum install easy-rsa

CREATING THE DIRECTORY

mkdir ~/easy-rsa

GIVING OWNERSHIP TO NAMED USER

chmod 700 /home/sebastian/easy-rsa

INITIALIZING THE KEYS

cd ~/easy-rsa

./easyrsa init-pki

CREATING THE VARS FILE

cd ~/easy-rsa

nano vars

VARS FILE

set_var EASYRSA_REQ_COUNTRY    "US"

set_var EASYRSA_REQ_PROVINCE   "VERMONT"

set_var EASYRSA_REQ_CITY       "BURLINGTON"

set_var EASYRSA_REQ_ORG        "CHAMPLAIN COLLEGE"

set_var EASYRSA_REQ_EMAIL      "sebastian.meredith@mymail.champlain.edu"

set_var EASYRSA_REQ_OU         "College"

set_var EASYRSA_ALGO           "ec"

set_var EASYRSA_DIGEST         "sha512" 

Building the CA

./easyrsa build-ca

CATTING THE CERT

cat ~/easy-rsa/pki/ca.crt

CREATING NEW FILE ON REMOTE BOX

nano /tmp/ca.crt
 
copy the keys in 

SIGNING THE CERT

INSTALLING OPENSSL 

sudo yum update

sudo yum install openssl

CREATING THE DIRECTORY

mkdir ~/practice-csr

cd ~/practice-csr

CREATING THE PRIVATE KEY

openssl genrsa -out sebastian-server.key

CSR

openssl req -new -key sebastian-server.key -out sebastian-server.req


SIGNING 

cd ~/easy-rsa
./easyrsa import-req /tmp/sebastian-server.req sebastian-server

./easyrsa sign-req server sebastian-server

scp pki/issued/sebastian-server.crt sebastian@your_server_ip:/tmp

scp pki/ca.crt sebastian@your_server_ip:/tmp

Link I used 

https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-debian-10

PLUS OTHER HELPFUL LINKS

https://www.golinuxcloud.com/install-openvpn-server-easy-rsa-3-centos-7/

https://www.centlinux.com/2021/05/install-easyrsa-certificate-authority-on-centos-rhel-8.html

https://help.endian.com/hc/en-us/articles/360009201753-How-to-generate-and-import-CA-Server-and-Client-certificates-from-an-external-host