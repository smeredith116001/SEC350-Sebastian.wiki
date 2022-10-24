Show interfaces

![image](https://user-images.githubusercontent.com/63372239/196215467-35c6183f-7407-48a1-8cc0-2628e5836335.png)


Show firewall

![image](https://user-images.githubusercontent.com/63372239/196215615-f64e318b-2888-425f-91bf-c83dc6025dd6.png)
Part 2

![image](https://user-images.githubusercontent.com/63372239/196215787-558aa0b7-dc25-4049-9ba3-78853542464f.png)

Part 3 

![image](https://user-images.githubusercontent.com/63372239/196215909-791a8ded-9b9e-403a-bcd8-ab1855f2149a.png)

Part 4

![image](https://user-images.githubusercontent.com/63372239/196216031-e86cc3b5-3da8-47b2-ae34-3f3fa5449e1c.png)

Part 5 

![image](https://user-images.githubusercontent.com/63372239/196216158-82ace69f-3010-4e02-a49a-e1026ce6b751.png)

Show Nat

![image](https://user-images.githubusercontent.com/63372239/196216434-ff83273e-9399-45a2-ba3a-d82ebcab4149.png)

Part 2

![image](https://user-images.githubusercontent.com/63372239/196216597-b91bf1b5-0d40-4d84-b60a-a67089604d2e.png)

Extra Notes

![image](https://user-images.githubusercontent.com/63372239/196218496-55a2d815-c3f7-4825-ae4f-681ca89d17d6.png)

Installing Ubuntu NGINX

Ensure that networking is operational 

sudo nano /etc/netplan/00-installer-config.yaml

![image](https://user-images.githubusercontent.com/63372239/197427516-62be6916-c8b0-4d4d-a5c4-90d8ecb88a69.png)

After networking is available run these two commands to install 

sudo apt update 

sudo apt install Nginx 

![image](https://user-images.githubusercontent.com/63372239/197426997-5b801eb3-d586-46e1-9a3a-f113950ba2d1.png)

Creating Passwordless User 

![image](https://user-images.githubusercontent.com/63372239/197426664-2b5daca1-6752-4474-9148-6b59b233e769.png)

Afterward, transfer files like Keys to other systems 

scp rsa_pub sebastian@10.0.5.52:/home/sebastian/