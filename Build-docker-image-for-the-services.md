*page label: [green ☘](Page-labels-and-category#%EF%B8%8F-green-sdfasf)* 

It is fairly easy to build docker images for Spring Boot apps following the guide:\
https://spring.io/guides/topicals/spring-boot-docker/

As the current Spring Cloud service projects already build jar packages (at CI/CD time), simply use the jar to build docker image:

`Dockerfile` e.g.
```yaml
FROM openjdk:8-jdk-alpine
# FROM adoptopenjdk/openjdk11:jre-11.0.6_10-alpine
# RUN apk update &&  apk --no-cache add curl   # for debugging
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]
```

You can test run raw docker container without deploying into kubernetes environment:
```bash
docker run -e "SPRING_PROFILES_ACTIVE=local" -p 80:8080 \ 
  --dns 172.17.100.xx --dns-search=my.net.work \
  --name my-svc-1 -t image-name-1
```