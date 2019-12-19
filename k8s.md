# 🤖🤖🤖🤖  

### kubectl  
* ```kubectl apply -f example-pod.yaml``` - adds or updates pod defined in example-pod.yaml
* ```kubectl api-resources``` - retrieves list of all resour ces we can also get using get, like in next command.
* ```kubectl get pods|services|deployments|pv <Any resource found using kubectl api-resources>``` - displays pods|services|deployments|pv running with some info.  
* ```kubectl delete -f >config-file>``` - deletes configuration file and all it configures  
* ```kubectl describe deployment example-deployment``` - displays detailed info of object  
* ```kubectl logs pod-with-interesting-logs``` - view logs of given pod.  

#### get latest image from docker into k8s  
* ```kubectl set image <object_type>/<object_name> <container_name>=<new_image_to_use>``` - updates the deployed image to the version specified that is checked into docker hub. This is an imperative solution to getting k8s to update with latest build from docker hub.  
* ```kubectl set image deployment/client-deployment client=samuelsegal/multi-client:v1``` - example of telling k8s to updateclient-deplyment with the version tagged as v1.

#### Secrets - storing passwords / private keys / etc..
* ```kubectl create secret generic <secret_name> --from-literal key=value``` - passwords / keys /etc...
* ```kubectl create secret docker-registry <secret_name> --from-literal key=value``` -  authentication for docker registry.
* ```kubectl create secret tls <secret_name> --from-literal key=value``` - keys for https setup.
 

### minikube
* ```minikube start``` - starts k8s.  
* ```minikube ip``` - get ip of the vm hosting k8s.  
* ```minikube dashboard``` - runs dashboard application for k8s management.  

### Ingress Controllers
#### Installation  - https://kubernetes.github.io/ingress-nginx/deploy/  
* ```kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/static/mandatory.yaml``` - mandatory command
* ```minikube addons enable ingress``` - for minikube