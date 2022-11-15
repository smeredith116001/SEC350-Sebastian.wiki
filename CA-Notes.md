FIREWALL RULES FOR LAN-TO-MGMT
![image](https://user-images.githubusercontent.com/63372239/201830503-bcefab84-3571-4f6d-99e3-61e60099cf40.png)

Second Part 

![image](https://user-images.githubusercontent.com/63372239/201830561-6606234b-5d73-447d-99fe-3d9dd874019d.png)

Third Part

![image](https://user-images.githubusercontent.com/63372239/201830756-c03390eb-0ced-4611-9f1b-f69f91a97d70.png)

Fourth Part 

![image](https://user-images.githubusercontent.com/63372239/201830830-db277cfa-cf73-42b4-8b3d-ebcd549969ad.png)

FIREWALL RICH RULES 

sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=172.16.200.12/28 source-port port =22 protocol=tcp accept' 

Next 

sudo firewall-cmd --reload to reload the firewall. 
 
Creating the key! 

openssl genrsa -des3 -out myhostname.key 4096

Create Certificate Signing Request!

openssl req -new -key myhostname.key -out myhostname.csr

Fields Required!

      Country Name: US
      State or Province Name: Vermont
      Locality Name: Burlington
      Organization Name: Champlain College
      Organizational Unit Name: SEC350
      Common Name: nginx01-sebastian
      Email Address: admin@sec350.net

Creating a password-less key!

cp myhostname.key myhostname.key.pw

openssl rsa -in myhostname.key.pw -out myhostname.key


Signing Key!

openssl x509 -req -in myhostname.csr -signkey myhostname.key -out myhostname.crt

Creating a directory to store the keys!

sudo mkdir /etc/nginx/ssl

moving keys to the directory

sudo cp myhostname.crt /etc/nginx/ssl

sudo cp myhostname.key /etc/nginx/ssl

Configuring Nginx for TLS!

sudo vim /etc/nginx/sites-available/default

    server {
            listen 443;
            server_name nginx01-sebastian;

            root /var/www/html;
            index index.html index.htm;

            ssl on;
            ssl_certificate /etc/nginx/ssl/myhostname.crt;
            ssl_certificate_key /etc/nginx/ssl/myhostname.key;

            ssl_session_timeout 5m;

            ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
            ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
            ssl_prefer_server_ciphers on;

            location / {
                    try_files $uri $uri/ =404;
            }
    }
Restarting Nginx

sudo service nginx restart


Link I used 

https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-debian-10

PLUS OTHER HELPFUL LINKS

https://www.golinuxcloud.com/install-openvpn-server-easy-rsa-3-centos-7/

https://www.centlinux.com/2021/05/install-easyrsa-certificate-authority-on-centos-rhel-8.html

https://help.endian.com/hc/en-us/articles/360009201753-How-to-generate-and-import-CA-Server-and-Client-certificates-from-an-external-host