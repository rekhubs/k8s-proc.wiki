
Discovery pod --> discovery deployment --> discovery service


After service deployed: \
![image](https://user-images.githubusercontent.com/5567035/127082986-ceb36b24-f5d3-410d-9c18-19329a868313.png)

Accessible from: 10.1.59.150:8761 \
But not 127.0.0.1:8761


============== DNS ===============

Enable DNS on microk8s!!!!!

![image](https://user-images.githubusercontent.com/5567035/127081876-6ce91f2f-43ce-4203-819b-451ff9078504.png)

![image](https://user-images.githubusercontent.com/5567035/127082080-1e01dcb7-2192-4191-ab0d-507f22f3145d.png)








After redeploy services, can curl service:port from inside a pod to another: \
![image](https://user-images.githubusercontent.com/5567035/127084281-dbc40fd1-1088-497e-a84d-a518a9c48e04.png)

If no dns config in edge deployment / pod yaml, resolv: \
`/etc/resolv.conf` \
![image](https://user-images.githubusercontent.com/5567035/127085065-131a4352-61e6-420d-96c9-b1afd3ad086d.png)

If set dnsPolicy: "None" with extra configs: \
![image](https://user-images.githubusercontent.com/5567035/127085131-6516011e-bce6-4b6a-b7e4-8474856d5552.png)

Setting dnsPolicy: "ClusterFirst" and with extra configs, works! 
* Edge can curl and register with Eureka with service name and port
* Hostname like MXXS-ST's can be parsed, so auth token can be retrieved, login working \
![image](https://user-images.githubusercontent.com/5567035/127085191-1023c63d-68d6-4671-9722-69baaf06e03a.png)


```yaml
      dnsPolicy: "ClusterFirst"
      dnsConfig:
        nameservers:
          - 172.17.100.11
        searches:
          - my.dev.network.com

        options:
          - name: ndots
            value: "2"
          - name: edns0
```

-------- deploy discovery as statefulSet, while others service (edge, edx-trans)
https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

Discovery pod name can be fixed (xxx-0, xxx-1), and can ping from edge pod: \
![image](https://user-images.githubusercontent.com/5567035/127084486-a898214c-1139-4f55-8369-e644806dbcdd.png)


------------ A quite high target 

1. curl serivce:port   ok
2. ping statefulSet.service    ok
3. cat /etc/reso     multiple trajectories, options
4. access external site. Meaning proxy and node dns both effective



------------ weird in edge pod



Yet, can open edge actuator from my local browser…




============== finally works! Generally.. 

1. eureka successfully find and register all services
2. eureka clients not using fixed IP, using stateful set generated dn instead
3. oauth2 with ADFS ST authentication working
4. Zuul endpoints accessible
5. EDX xml trans service endpoints accessible, and xml service can connect to dev env db and get data and populate to REST APIs
6. authentication permission control working














------------ k8s disgusting dns issues!!!

Known issues 
Some Linux distributions (e.g. Ubuntu) use a local DNS resolver by default (systemd-resolved). Systemd-resolved moves and replaces /etc/resolv.conf with a stub file that can cause a fatal forwarding loop when resolving names in upstream servers. This can be fixed manually by using kubelet's --resolv-conf flag to point to the correct resolv.conf (With systemd-resolved, this is /run/systemd/resolve/resolv.conf). kubeadm automatically detects systemd-resolved, and adjusts the kubelet flags accordingly.
Kubernetes installs do not configure the nodes' resolv.conf files to use the cluster DNS by default, because that process is inherently distribution-specific. This should probably be implemented eventually.
Linux's libc (a.k.a. glibc) has a limit for the DNS nameserver records to 3 by default. What's more, for the glibc versions which are older than glibc-2.17-222 (the new versions update see this issue), the allowed number of DNS search records has been limited to 6 (see this bug from 2005). Kubernetes needs to consume 1 nameserver record and 3 search records. This means that if a local installation already uses 3 nameservers or uses more than 3 searches while your glibc version is in the affected list, some of those settings will be lost. To work around the DNS nameserver records limit, the node can run dnsmasq, which will provide more nameserver entries. You can also use kubelet's --resolv-conf flag. To fix the DNS search records limit, consider upgrading your linux distribution or upgrading to an unaffected version of glibc.
If you are using Alpine version 3.3 or earlier as your base image, DNS may not work properly due to a known issue with Alpine. Kubernetes issue 30215 details more information on this

From <https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/> 


----------------- k8s forward

The port is only forwarded while the kubectl process is running, so you can just kill the kubectl process that's forwarding the port. In most cases that'll just mean pressing CTRL+C in the terminal where the port-forward command is running.
Share
Edit
Follow
Flag
answered May 18 '16 at 1:18

Alex Robinson
10.8k22 gold badges3030 silver badges49

From <https://stackoverflow.com/questions/37288500/how-to-undo-a-kubectl-port-forward/53948474> 




----------------------- port forwarding for 443 and other under 1000 ports

Forwarding 443 with kubectl requires root permission, better have a demon 

iptables

rinetd \
https://manpages.debian.org/unstable/rinetd/rinetd.8.en.html
http://manpages.ubuntu.com/manpages/focal/man8/rinetd.8.html

Socat \
https://www.linux.com/news/socat-general-bidirectional-pipe-handler/
https://www.redhat.com/sysadmin/getting-started-socat

Nginx and others, HAproxy, traefik, envoy, etc.


Port forwards are generally for short term debugging, not “hours”. What you probably want is a NodePort type service which you can then connect to directly.

answered Feb 1 '20 at 20:00   coderanger  From <https://stackoverflow.com/questions/60019750/getting-a-connection-timeout-issue-with-port-forwarding-in-kubernetes> 


------------------------ rinetd, working with k8s

https://manpages.debian.org/unstable/rinetd/rinetd.8.en.html

Config: \
/etc/rinetd.conf

Log: \
/var/log/rinetd.log

Restart, refresh configs:  \
Grep rinetd and kill -9 and run 

Configs and logs

![image](https://user-images.githubusercontent.com/5567035/127083588-ab2362ab-7f7c-45d5-9b10-01dcfc9fe4ed.png)

----------------- use NodePort type service instead of port-forwarding

https://kubernetes.io/docs/concepts/services-networking/service/#nodeport

• NodePort: Exposes the Service on each Node's IP at a static port (the NodePort). A ClusterIP Service, to which the NodePort Service routes, is automatically created. You'll be able to contact the NodePort Service, from outside the cluster, by requesting <NodeIP>:<NodePort>.

From <https://kubernetes.io/docs/concepts/services-networking/service/#nodeport> 

