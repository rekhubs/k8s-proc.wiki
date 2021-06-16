*page label:* [*orange* 🍊](Page-labels-and-category)

- [0. Workloads & todo](#0-workloads-todo)
  - [todo](#todo)
- [1. Discovery/Eureka](#1-discoveryeureka)
- [2. Edge/Zuul](#2-edgezuul)
- [3. OAuth2 authentication with my ADFS server](#3-oauth2-authentication-with-my-adfs-server)
- [4. Business services](#4-business-services)
  - [4.1 my-ui-service](#41-my-ui-service)
  - [4.2 diagnostic-image-service](#42-diagnostic-image-service)


#### 0. Workloads & todo
![image](https://user-images.githubusercontent.com/5567035/122145195-e7941000-cea8-11eb-8b15-9c74676cd14d.png)

##### todo
- dns fixation  (done)
    - a. pod to pod, use hostname? Or ip
    - b. eureka ip working, can use hostname

- try connecting to ES dev instance  (done, working)
- java 11 instance and mvn
- tidy up and documentation 
- join and manage more nodes
- use native k8s ingress routing + auth solution, migrate from Zuul + AD

#### 1. Discovery/Eureka
![image](https://user-images.githubusercontent.com/5567035/122145813-0e067b00-ceaa-11eb-8c59-1d52d30f7749.png)

![image](https://user-images.githubusercontent.com/5567035/122145916-39896580-ceaa-11eb-813e-57dbd0058a9d.png)

![image](https://user-images.githubusercontent.com/5567035/122146199-b61c4400-ceaa-11eb-9502-ebe063c70d71.png)


#### 2. Edge/Zuul
![image](https://user-images.githubusercontent.com/5567035/122146468-3642a980-ceab-11eb-9656-0592692f73d8.png)


#### 3. OAuth2 authentication with my ADFS server 
*UI not suitable for upload*


#### 4. Business services 
##### 4.1 my-ui-service
![image](https://user-images.githubusercontent.com/5567035/122149253-e3b7bc00-ceaf-11eb-8478-c3325b5feb0e.png)

##### 4.2 diagnostic-image-service 
- Working with remote DB 
- Working with remote Elasticsearch
- Angular 11 frontend built and running

![image](https://user-images.githubusercontent.com/5567035/122149809-c9321280-ceb0-11eb-8312-06046294a836.png)
  