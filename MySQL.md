###  MySQL Notes  
***  
* Discover port mysql runs on   

``` mysql> SHOW GLOBAL VARIABLES LIKE 'PORT';   ``` 
 

* Generate mysql script  
  
``` mysqldump -u YourUser -p YourDatabaseName > wantedsqlfile.sql  ```

  
* Display nicely formatted rows when using command prompt client using \G 
  
``` select * from yo_table\G  ```

* Reset root password
  
``` 
  1. Stop the mysqld server, this varies per install
  2. Run the server in safe mode with privilege bypass
      sudo mysqld_safe --skip-grant-tables & 
  4. set a new password and flush the permissions & quit:
      mysql -u root
      UPDATE mysql.user SET Password=PASSWORD('password') WHERE User='root';
      FLUSH PRIVILEGES;
      \q  
```  
* [[Open MYSQL Port on AWS | AWS]]  
* Using home brew start stop the daemon:  
  * ```brew services start mysql@5.6```  
  * ```brew services stop mysql@5.6```  