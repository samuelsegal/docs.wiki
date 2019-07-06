### Commands  
* Add path to environment variable $PATH  
  * `sudo vim /etc/paths`  
* Sort the ls command
  * `ls -l | sort -k 4` sorts by 4th field in list table  
  * `ls -lt` sorts by date  
* Count the number of files in a directory  
  * `ls -l /directory/to/count | egrep -c '^-'`  
* Look at general host info  
  * ```hostinfo``` OR ```system_profiler``` for a more verbose report  
* Check memory statistics 
  * ```top -l 1 | head -n 10 | grep PhysMem | sed 's/, /n /g'```   
* sudo the previous command  
  * ```sudo !!``` so if previous command was ```vi /etc/hosts```, ```sudo !!``` would execute ```sudo vi /etc/hosts```  
* avoid  command being in history  
  * Simply prefix command with a leading space  
* bring the previous into an editor so you can modify and rerun. (good for long bad commands, replaces the need to use up key and slowly moving cursor to fix previous command) 
  * ```fc```  


***  
**Command Substitution**  
* Use back ticks to return results of a command inside a command   
  * to open every java file in vim:  vim \`locate *.java\
  * same thing though in split window:  vim -o \`locate.java\`   

**Typing emojies**  
* Enter the following to bring up an emoji selection tool in any editor  
  * `Cmd Ctrl Spacebar` 
   
**Vim**   
* Select Rectangular block of code for copy / cut / paste  
  * `ctl -> v`


**Users / Groups**  
* List all users on a system  
  * $ cat /etc/passwd  
* List logged in users / groups  
  $ users  
  $ groups | $ groups user_name  

***  
**Networking**  
* List open ports  
  *  ```netstat -putan | grep $PORT```    
  *  ```netstat -ln | awk '/^(tcp|udp)/ { split($4, a, /:/); print $1, a[2]}' | sort -u```  
  *  ```lsof -i :port -S```   
* Using fkill ```npm install fkill```  we can kill processes running on a specific port using :  
  *  ```fkill :8080```  

**Mac**  
* Turn screen off while keeping computer on  
  * ctl -> shift -> power button  

  

