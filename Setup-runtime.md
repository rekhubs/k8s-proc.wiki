*page label:* [*purple* 👾](Page-labels-and-category)

### MicroK8s
https://microk8s.io/docs

#### Installation
Snap --> MicroK8s \
https://microk8s.io/docs \
https://snapcraft.io/docs/installing-snap-on-ubuntu

* Snap proxy

A system option was added in snap 2.28 to specify the proxy server.
~~~
$ sudo snap set system proxy.http="http://<proxy_addr>:<proxy_port>"
$ sudo snap set system proxy.https="http://<proxy_addr>:<proxy_port>"
~~~
answered May 25 '19 at 3:07 Beta Kuang \
From <https://askubuntu.com/questions/764610/how-to-install-snap-packages-behind-web-proxy-on-ubuntu-16-04> 

* Trust snap sites CA certs

Installing a CA
Copy your certificate in PEM format (the format that has ----BEGIN CERTIFICATE---- in it) into /usr/local/share/ca-certificates and name it with a .crt file extension.
Then run sudo update-ca-certificates.
Caveats: This installation only affects products that use this certificate store. Some products may use other certificate stores; if you use those products, you'll need to add this CA certificate to those other certificate stores, too. (Firefox Instructions, Chrome Instructions, Java Instructions)

From <https://superuser.com/questions/437330/how-do-you-add-a-certificate-authority-ca-to-ubuntu> 

#### add ons 
https://microk8s.io/docs/addons

Check functions enabled if issue related to topics:

![image](https://user-images.githubusercontent.com/5567035/121288085-e9088a00-c936-11eb-93da-a710abe9e540.png)


#### configs 
Setup proxy
https://microk8s.io/docs/install-proxy

#### hello world, deploy an app
https://kubernetes.io/docs/tutorials/kubernetes-basics/ \
![image](https://user-images.githubusercontent.com/5567035/121288242-29680800-c937-11eb-97d2-a92456dd07ad.png)


#### after dashboard running
*dashboard see page TODO*

http://172.17.100.177:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/ \
http://127.0.0.1:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

On xfce4 \
![image](https://user-images.githubusercontent.com/5567035/121288391-66cc9580-c937-11eb-91fa-7151a787df91.png)

On default desktop \
![image](https://user-images.githubusercontent.com/5567035/121288555-ad21f480-c937-11eb-9b0d-e344df328b74.png)

