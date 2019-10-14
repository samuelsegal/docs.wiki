# Notes 
 - Prefer ```npx create-react-app app``` in place of npm global install of create-react-app app. npx provides the latest libraries and is less like to have dependency conflicts.  

## Higher Order Components (HOC)  
#### Steps to Building a HOC  
* Write the logic you want to reuse in a component  
* Create a HOC file and add the HOC scaffold  
* Move the reusable login into the HOC  
* Pass props/config/behavior through to the child  

## Middle Ware  
* works similar to the filter chain in servlets  
* Intercepts actions before they are sent the reducer  

### Absolute Path configuration  
* create .env file in root dir and add ```NODE_PATH=src/```  