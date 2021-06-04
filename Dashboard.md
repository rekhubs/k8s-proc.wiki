
Doc

https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/


kubectl proxy

~~~
vaadmin@VCGRNDEV67 ~ > token=$(microk8s kubectl -n kube-system get secret | grep default-token | cut -d " " -f1)
microk8s kubectl -n kube-system describe secret $tokenvaadmin@VCGRNDEV67 ~ > microk8s kubectl -n kube-system describe secret $token
vaadmin@VCGRNDEV67 ~ > echo $token
default-token-4hk8n
vaadmin@VCGRNDEV67 ~ > microk8s kubectl -n kube-system describe secret $token
Name:         default-token-4hk8n
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name: default
              kubernetes.io/service-account.uid: d8bcfaff-4630-4681-8530-87112cb2c610

Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     1103 bytes
namespace:  11 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6ImJQZ0F3b0d0dDZwWWVVNHpRbXNPbG5oZFRadjlG....
~~~

On Ubuntu default desktop \


On xfce4 \


