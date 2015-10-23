## Sprint 1:
* Learning about Spring cloud and a subset of the projects under Netflix OSS.
* Challenges faced while getting started with building simple services:
 * Difficulty getting used to the fact that there is a lot of functionality that is hidden from the programmer. On one hand I am happy that I do not have to spend time with boilerplate code to configure my web service (eg: connect to Mongo) but on the other hand I feel like I lack the depth to look under the hood.
 * Since I am new to using Maven, it took a while to understand and get used to managing dependencies with it.

## Sprint 2:
* Developed Movie and Ratings services that expose a complete REST API. Ability to GET, POST, PUT and DELETE. 
* Developed an Aggregator Service that serially gathers the data from both services using Eureka to discover where each service endpoints are. Plan to improve it to make concurrent requests in the next sprint.
* Challenges:
 * Noticed that a few services failed to start with the error stating `Port already in Use` even though there was no other service running at that port as confirmed with `lsof -i:<port>`. 
* Getting used to programming with Spring and now actually starting to like the fact that so little code can accomplish so much.

## Sprint 3:
* Developed a new aggregator using RxJava's Observable and Observer. Now able to make concurrent requests to each micro service in order to get back results and aggregate.
* Challenges:
 * Need to do some benchmarking of performance improvements as compared to the serial approach. Unfortunately there is no way for me to see this with services of low complexity as the ones currently developed.
 * How do I handle errors that are propagated from the different micro services on the aggregator? Need to look into different types of error handling and possibly code patterns on how the handlers can be written.

## Sprint 4:
* Developed a web front end that can display a simple UI with the different elements that are returned by the API gateway on different calls.
* Started looking into deploying services using Docker. Doing a lot of reading on how to use/maintain Docker images.
* Challenges:
 * No specific challenges faced in this sprint. Only a little confused about how to deploy the database layer once we deploy our services using containers.

## Sprint 5:
* Deployed all my services: `ratings-services`, `movie-service` and `api-gateway` along with `eureka-service` and `mongodb` to AWS using Docker images. 
* All services were connected to a single running container of MongoDB using container linking.
* Challenges:
 * Networking was a big challenge. Still not sure how the services can find each other if they are deployed on different EC2 instances as the IP that they register with on Eureka is with the internal ip that is allocated to each container by the host machine. By default it was seen that the container's register to Eureka using the container ID that is assigned to them. Needed to set a config in order to register with IP addresses. But still the problem of running containers on different instances remains.
* Learnt a lot about Docker and how to work with Docker images.
Docker commands used to run the containers:
```
docker run -p 27017:27017 --name mongo -d mongo
docker run --name eureka -d -p 8761:8761 abhishekshivanna/eureka
docker run --name movies --link mongo:mongo -d -p 9090:9090 abhishekshivanna/movie-service
docker run --name ratings --link mongo:mongo -d -p 8181:8181 abhishekshivanna/ratings-service
docker run --name api-gateway --link mongo:mongo -d -p 9999:9999 abhishekshivanna/api-gateway
```

## Sprint 6:
In this sprint I tried getting the services which are deployed on Docker containers to be able to register with Eureka using the host's IP and Port binding.
I first tried creating a VPC on AWS with a range of IP addresses that could be shared among all EC2 instances that would be in the cluster. The goal was to somehow get the Docker daemon to allocate IPs to the containers in this IP range, so that the all services if launched within this cluster will register with Eureka with the IPs and be reachable.

But this attempt was in futile as it seems like there was no way to get the Docker daemon to allocate IPs from this range. Various articles were followed in order to get this working.

[http://sttts.github.io/docker/network/2015/01/31/poor-mens-cluster-container-ips.html](http://sttts.github.io/docker/network/2015/01/31/poor-mens-cluster-container-ips.html)

[http://www.slideshare.net/sttts/docker-clusternetworking](http://www.slideshare.net/sttts/docker-clusternetworking)

I also tried AWS's ECS inorder to launch our services, but ECS also suffers from the same problems as not having a cluster wide IP range assigned to a container that reachable across nodes.

Finally, an approach that seems to work best is to use the PORT and HOST IP passed in as environment variables to register with eureka.
The following script is used to launch an instance on an EC2 instance.

```bash
#!/bin/bash

SERVICE_PORT=$(python -c 'import socket; s=socket.socket(); s.bind(("", 0)); print(s.getsockname()[1]); s.close()')
HOST_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
EUREKA_IP=52.23.233.86
EUREKA_PORT=8761

docker run -d -e SERVICE_PORT=$SERVICE_PORT -e HOST_IP=$HOST_IP -e EUREKA_IP=$EUREKA_IP -e EUREKA_PORT=$EUREKA_PORT -p $SERVICE_PORT:$SERVICE_PORT abhishekshivanna/$1
```
It is to be noted that the IP and PORT on which the Eureka service runs on needs to be known in advance.
Also the application.yml needed modification in order to be able to find Eureka and register with it using this approach. The changes to application.yml are:
```yaml
server:
  port: ${SERVICE_PORT}

eureka:
  client:
    serviceUrl:
      defaultZone: http://${EUREKA_IP}:${EUREKA_PORT}/eureka/
  instance:
    ip-address: ${HOST_IP}
    prefer-ip-address: true

spring:
  application:
    name: frontend

```