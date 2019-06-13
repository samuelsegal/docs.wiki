## Docker  

### Commands  
* ```docker help```  
* ```docker ps```  
* ```docker image inspect mongo```    
* ``` docker images```  - list images
* ```docker images -q --no-trunc``` - shows full key for each image  
* ```docker run -p 27017:27017 -v /Users/samuelsegal/dev/docker/data/mongo:/data/db -d mongo```  
* ```docker run -d --hostname samo-rabbit --name sam-rabbit -p 8080:15672 -p 5671:5671 -p 5672:5672 rabbitmq:3-management```  
* ```docker rm $(docker ps -a -q)``` - Delete all stopped containers  
* ```docker kill $(docker ps -q)``` - Kill all running processes  
* ```docker rmi $IMAGE_NAME``` - Delete an image  
* ```docker rmi $(docker images -q -f dangling=true``` - Delete untagged ( dangling) images  
* ```docker rmi $(docker images -q)```  
* ```docker volume rm $(docker volume ls -f dangling=true -q)``` - Remove dangling volumes  
* ```docker exec -it containerid /bin/bash``` - get inside  
* ``` sudo npm install -g goinside```   then   ```goinside docker_container_name```  
* ```sudo docker run -i -t ubuntu:latest /bin/bash```  

## Tags  
* [registryhost/username/name:tag]  

## References . 
* https://springframework.guru/docker-cheat-sheet-for-spring-devlopers/   
