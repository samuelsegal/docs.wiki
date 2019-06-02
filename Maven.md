### Maven Notes  
***  
Retrieve remote repository
   
```
mvn org.apache.maven.plugins:maven-dependency-plugin:2.1:get \
    -Dartifact=groupId:artifactId:version[:packaging] \
    -DrepoUrl=http://repository.mycompany.com/ 
```  