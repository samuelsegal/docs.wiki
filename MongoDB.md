### Mongo Reference  
***  
* Run mongo daemon as background process  
    mongod --fork --logpath /var/log/mongo/mongo.log --logappend  
* Stop back ground process
    pkill -f -9 "mongod --fork --logpath /var/log/mongod.log" 
* Import csv / json files  
    mongoimport --db users --collection contacts --file contacts.json  
* Create a geospatial index  
```  
db.collection.createIndex( { <location field> : "2dsphere" } )  
```  
* Remove all indexes  
  db.collection.dropIndexes()  
* Create user
```

db.createUser(
  {
    user: 'sample',
    pwd: 'some password',
    roles: [ { role: 'userAdmin', db: 'gigety' } ]
  }
);
``` 

## Docker  
* ```docker run -d -p 27017-27019:27017-27019 --name mongodb mongo:4.0.4```  
* ```docker exec -it mongodb bash```  
* ```mongo```  
* ```show dbs```  


