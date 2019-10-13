### Mongo Reference  
***  
* Run mongo daemon as background process  
    mongod --fork --logpath /var/log/mongo/mongo.log --logappend  
* Import csv / json files  
    mongoimport --db users --collection contacts --file contacts.json  
* Create a geospatial index  
```  
db.collection.createIndex( { <location field> : "2dsphere" } )  
```  
* Remove all indexes  
  db.collection.dropIndexes()  

## Docker  
* ```docker run -d -p 27017-27019:27017-27019 --name mongodb mongo:4.0.4```  
* ```docker exec -it mongodb bash```  
* ```mongo```  
* ```shoqw dbs```  


