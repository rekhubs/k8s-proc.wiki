*page label:* [*orange* 🍊](Page-labels-and-category)

**workloads - apps / pods / deployments / services**


##### mapping / populating docker run command args to kube yaml
```bash
sudo docker run -e "SPRING_PROFILES_ACTIVE=${envir}" \
    -p 80:8080 --dns 172.17.100.11 --dns-search=my.dev.net.work \
    --name $ctnname -t $image
```

==>
```yaml
apiVersion: v1
kind: Pod
metadata:
  namespace: default
  name: xxx-soap-service-kubernetes-pod-test
spec:
  containers:
    - name: xxx-soap-dev-kub
      image: my-tradev/xxx-soap-service
      imagePullPolicy: Never
      env:
        - name: SPRING_PROFILES_ACTIVE
          value: "dev"
#      ports:
#        - name: foo
#          port: 80
#          targetPort: 8080
  dnsPolicy: "None"
  dnsConfig:
    nameservers:
      - 172.17.100.11
    searches:
      - my.dev.net.work
    options:
      - name: ndots
        value: "2"
      - name: edns0
```



##### Port Forwarding
```bash
kubectl port-forward pods/xxx-soap-service-kubernetes-pod-test  8989:8080 
# (outside):(inside-pod)

# e.g. 
kb port-forward  discovery-service-kubernetes-pod-test  8761:8761 &
```

##### docker deploy to k8s
https://docs.docker.com/get-started/kube-deploy/

