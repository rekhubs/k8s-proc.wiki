*page label:* [*orange* 🍊](Page-labels-and-category)

##### Working with locally built images without a registry 
https://microk8s.io/docs/registry-images
```bash
docker images
docker save mynginx > myimage.tar
microk8s ctr image import myimage.tar
```