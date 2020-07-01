
* ```ngnix -s stop``` - stop server.   
* ```sudo nginx -c /Users/samuelsegal/dev/docker-grider/complex/nginx/default.conf -t``` - validate configuration file.  - https://dev.to/simdrouin/validate-your-nginx-configuration-files-easily-with-docker-4ihi
* ```nginx -s reopen``` - reopen log files
* ```less +F /usr/local/var/log/nginx/error.log``` - view error logs
* ```less +F /usr/local/var/log/nginx/access.log``` - view access logs 

### https://nginx.org/en/docs/switches.html