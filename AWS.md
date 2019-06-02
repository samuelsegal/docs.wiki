## AWS Set UP  
***  

*  sudo yum install tomcat8-webapps tomcat8-docs-webapp tomcat8-admin-webapps
*  redirect port 80 to 8080 and 443 to 8443 using ip tables
```  
sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 80 -j ACCEPT
sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT
sudo /sbin/iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080  
sudo iptables -t nat -I PREROUTING -p tcp --destination-port 443 -j REDIRECT --to-ports 8443
```  
*  Note: to auto redirect HTTP -> HTTPS. In combination with IPtables as described above also modify server.xml with following:  
```
<Connector port="8080"
           enableLookups="false"
           redirectPort="443" />

<Connector port="443" protocol="HTTP/1.1"
           enableLookups="false"
           redirectPort="8443" />
```  
*  create an elastic ip address  from aws console - (elastic ip from left menu)  
*  associate the elastic ip with the running instance ip - ( right click choose associate ) 
      *  NOTE: you now use this elastic ip to ssh to your linux running instance  
*  [[configure tomcat server.xml | tomcat]] to allow multiple domains to point to same tomcat instance.  
      *  NOTE deploy individual app wars to directory as ROOT.war (i.e. $TOMCAT_HOME/webapp/$APP_DIR/ROOT.war)  
 
***  

## Open Connection to MySQL on EC2
***  

### In order to connect from another server such as home machine localhost  

* SSH to EC2 instance and head over to your myself configuration file located at /etc/.cnf. Add bind-address=0.0.0.0 to replace or create new bind-address setting.  
* Open inbound port from EC2 Security group configured for EC2 instance mysql runs on  
* sudo service mysqld restart  
* GRANT ALL PRIVILEGES on \*.\* to '&USER'@'$WAN' IDENTIFIED BY '$PASSWORD';  
Note: $WAN is public IP from where you want to connect, using '%' is like wild card to mean any host.  

***  

## Open Connection to Mongo on EC2
***  

### In order to connect from another server such as home machine localhost  

* Open inbound mysql port @ 3306( or whatever port mysqls running on from EC2 Security group configured for EC2 instance mysql running on  
