# 🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢🚢 

## Workflow to creating a multi service stack on many nodes
##### Create many nodes - at least 3, always use odd number of managers https://youtu.be/Qsv-q8WbIZY
1) ```docker-machine create node1```
2) ```docker-machine create node2```
3) ```docker-machine create node3```

##### Set you shell environment to use node1 as docker environment
4) ```eval $(docker env node1)```

##### Log into Node 1
5) ```docker-machine ssh node1```
6) ```docker swarm init --advertise-addr eth1```
7) ```docker swarm join-token manager```
8) Copy the join command, log out of node1, log into and to node1 and node2 and run the join command

##### Generate yaml via composition
9) ```docker-compose -f docker-compose.yml -f docker-compose.dev.yml config > dev.yml```

##### Deploy stack
10) ```docker stack deploy -c dev .yml name-for-stack```

#

## Docker-compose  
* ```docker-compose up --build``` -  builds and runs docker-compose.yml file in same directory.  
* ```docker-compose up -d --no-deps``` - starts any stopped services.  
* ```docker-compose build service``` - rebuilds service.  
* ```docker-compose ps``` - displays containers status in relation to docker-compose.yml file of pwd.  

## Docker  
<p>
Docker is a Linux virtual machine that utilizes names spaces and control groups for managing containers.
Containers contain / execute / manage processes that talk to specified areas of hardware as configured.
</p>  
 
#### Docker tag Etiquette 
```docker build -t $id/$repo_name:version``` 

* ```systemctl start docker``` - start docker  
* ```docker ps -a``` - list all docker containers   
* ```docker start $CONTAINER```  - starts a docker container  
* ```docker inspect $CONTAINER``` - shows details about container, works with image / container ids / names  
* ```docker logs $CONTAINER -f``` - tails container logs  
* ```docker system prune``` - removes all stopped containers as well as dangling images, networks and all build cache
* ```docker tag d96e9bd6373f user/image-name:latest``` - renames image.  

## Connecting to MySQL running on Docker  

* First it must be know that this describes how to connect from a docker client to a docker server. Out of the box docker will not allow a mysql client running outside of the docker network to access a docker ip.  
* So first install mysql docker 
  * ```docker run --name=some-mysql -e MYSQL_ROOT_PASSWORD=password -d mysql:latest``` 
#### Then to connect we have many options  
1. Connect to the container and use local mysql cli 
   * ```docker exec -it some-mysql bash```  - connects us to the mysql machine
   * ```mysql -u root -p``` - connects us to mysql cli  

2. Write a spring boot app and deploy it to its own docker container.   

## Connecting Spring boot docker container to mysql docker container  

This requires both containers to be on the same docker network  
* Create a file named Dockerfile in the root directory of your spring-boot application  
* Dockerfile example:  
```
From openjdk:8
copy ./build/libs/app-0.0.1-SNAPSHOT.jar app-0.0.1-SNAPSHOT.jar
CMD ["java","-jar","app-0.0.1-SNAPSHOT.jar"]
```  
* ```gradlew build``` - build the spring-boot application  
* ```docker image build -t $IMAGE_NAME_OF_YOUR_CHOICE .```  
* ```docker images``` - you should see your new image in the list.  
* ```docker container run --network network_name --name app -p 8080:8080 -e ENV_VARIABLE=$ENV_VARIABLE -d app```  
  * runs gigety-user-registration on gigety network : port: 8080   
  * also -e sets environment variables. so for spring-boot apps that use environment variables in .yml such as spring.mail.password=${GMAIL_SECRET}, we can pass these variables using -e, super helpful.  


## Network  
* ```docker network ls``` - list docker networks   
* ```docker network connect $NETWORK_NAME $DOCK_CONTAINER_NAME```  - Adds a container to an existing network  


### Commands  
* ```docker logs -t $Container_Name```  
* ```docker help```  
* ```docker ps```  
* ```docker image inspect mongo```    
* ``` docker images```  - list images
* ```docker images -q --no-trunc``` - shows full key for each image  
* ```docker run -p 27017:27017 -v /Users/samuelsegal/dev/docker/data/mongo:/data/db -d mongo```  
* ```docker run -d --hostname samo-rabbit --name sam-rabbit -p 8080:15672 -p 5671:5671 -p 5672:5672 rabbitmq:3-management```  
* ```docker rm $(docker ps -a -q -f status=exited)``` - deletes a stopped and exited containers  
* ```docker rm $(docker ps -a -q)``` - Delete all stopped containers  
* ```docker kill $(docker ps -q)``` - Kill all running processes  
* ```docker rmi $IMAGE_NAME``` - Delete an image  
* ```docker rmi $(docker images -q -f dangling=true)``` - Delete untagged ( dangling) images  
* ```docker rmi $(docker images -q)```  
* ```docker volume rm $(docker volume ls -f dangling=true -q)``` - Remove dangling volumes  
* ```docker exec -it containerid $CMD``` - executes the command in the container, the -i cause access to go straight to STDIN of given CMD. The -t makes it pretty, so we see the processes usual terminal behavior 
* ``` sudo npm install -g goinside```   then   ```goinside docker_container_name```  
* ```sudo docker run -i -t ubuntu:latest /bin/bash```  
* ```eval $(minikube docker-env)``` - updates docker client to use minikube environment in current terminal window.  
* ```docker search ubuntu``` - searches docker public repo (docker-hub) for ubuntu images.  
* ```docker images | sort -k7 -h -r``` - list images sorted by size

### Push to docker hub  
```
docker build -t test-web-server .
docker run --name test-web-server USER/test-web-server
docker commit -m "pushing new build" -a "NAME" test-web-server USER/test-web-server:latest
docker login
docker push USER/test-web-server
```  

## Tags  
* [registryhost/username/name:tag]  

## References . 
* https://springframework.guru/docker-cheat-sheet-for-spring-devlopers/   
* https://www.javainuse.com/devOps/docker/docker-mysql  
