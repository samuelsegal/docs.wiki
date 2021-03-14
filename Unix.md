### Helpful System information commands
  * #### ```memory_pressure```
    * Memory stats  
  * #### ```top``` or ```htop`` for interactive:
    * ```htop``` - interactive realtime analysis of processes. clickable, sortable, very nice.
    * ```top -o -cpu``` - View process info realtime sorted by cpu usage. -o sorts. the -cpu displays in descending order 
    * ```top -o +cpu_me``` would be ascending by cpu_me value.
  * #### ```sysctl```:
    * ```sysctl -a``` - list all the system variables you can view
    * ```sysctl vm.swapusage``` - view value for variable swapusage
  * ```sw_vers``` - display os version
  * ```systemsetup``` - Command-line access to the generalsettings normally accessed by the System Preferences GUI app
  * ```networksetup help``` - List all networksetup commands for access to network info
  * #### ```system_profiler```: 
       <p>Reports on the hardware and software configuration of the system.  It can generate plain text reports or XML reports which can be opened with System Information.appProgress and error messages are printed to stderr while actual report data is printed to stdout. Redirect stderr to /dev/null to suppress progress and error messages.</p>
  * #### ```vmstat 5``` or ```vm_stat 5``` for mac:
      <p>displays Mach virtual memory statistics.  If the optional interval is specified, then vm_stat will display the statistics every interval seconds.  In this case, each line of output displays
     the change in each statistic (an interval count of 1 displays the values per second).  However, the first line of output following each banner displays the system-wide totals for each statistic.  If a
     count is provided, the command will terminate after count intervals.</p> 
  * #### ```lsof``` - list of files
      <p>Lsof command used in many Linux/Unix like system that is used to display list of all the open files and the processes. The open files included are disk files, network sockets, pipes, devices and processes. One of the main reason for using this command is when a disk cannot be unmounted and displays the error that files are being used or opened. With this commmand you can easily identify which files are in use. The most common format for this command is.</p>
  * #### ```tcpdump```:
     <p>Tcpdump one of the most widely used command-line network packet analyzer or packets sniffer program that is used capture or filter TCP/IP packets that received or transferred on a specific interface over a network. It also provides a option to save captured packages in a file for later analysis.</p>
  * #### ```printenv``` - list all current environment variables

### File Searching
* grep [options] pattern [files]
  * ```grep 'closed\|open' /Users/home/samo/file.txt```
  * ```grep search-term file.txt -c``` - returns count results
  * ```grep -r "samo" /etc``` - search recursively through all files in a directory
  * ```find . -name "*.log" | grep -i data``` - finds any json files that have data in the file name
  * ```netstat -an | grep 22``` - check whats listening on port 22

### Commands  

* View size of files or directories  
  * ```du -sh /usr/name/dir/or-file```  
  * ```du -sh /dir/*``` - lists size of all files in the directory  
* Search all files in given dir for content  
  * ```grep -r 'what-to-search-for' /directory-to-search```  
* Add path to environment variable $PATH  
  * `sudo vim /etc/paths`  
* Sort the ls command
  * `ls -l | sort -k 4` sorts by 4th field in list table  
  * `ls -lt` sorts by date  
  * `ls -halt` sorts by date and print human readable file sizes   
* Count the number of files in a directory  
  * `ls -l /directory/to/count | egrep -c '^-'`  
* List or find all files in a directory and its subdirectories  
  * `find . -type f`  
* Find and PRINT all files NOT of a certain type including subdirectories  
  * `find . -not -name '*.ts' -type f -print`  
* Find and PRINT all files OF a certain type including subdirectories  
  * `find . -name '*.ts' -type f -print`  
* Find and DELETE all files NOT of a certain type including subdirectories  
  * `find . -not -name '*.ts' -type f -print`  
* Look at general host info  
  * ```hostinfo``` OR ```system_profiler``` for a more verbose report  
* Check memory statistics 
  * ```top -l 1 | head -n 10 | grep PhysMem | sed 's/, /n /g'```   
* sudo the previous command  
  * ```sudo !!``` so if previous command was ```vi /etc/hosts```, ```sudo !!``` would execute ```sudo vi /etc/hosts```  
* Avoid  command being in history  
  * Simply prefix command with a leading space  
* Bring the previous into an editor so you can modify and rerun. (good for long bad commands, replaces the need to use up key and slowly moving cursor to fix previous command) 
  * ```fc```  
* Tunnel with ssh. Below command will bind local port 3000 to remote host's 127.0.0.1 on port 8080. Helpful when a need to access a private resource on cloud server without exposing port is desired.   
  * ssh -L 3000:127.0.0.1:8080 root@remote-host.com -N
* Create many folders with 1 command  
  * ```mkdir -p folder/{f1,f2,f3}/{n1,n2,n3}```  - creates /folder/f1/n1 /folder/f1/f2 ...  
  * ```mkdir -p folder/{1...100}``` - creates folder/1 folder/2 ...  
* exit terminal, leaving all processes running  
  * ```disown -a && exit```  
* Intercept stdout to and log to file  
  * ```tee -a log``` - ```cat file.txt | cat > /dev/null``` could be logged via ```cat file.txt | tee -a log.log | cat > /dev/null ```  
* invoke utility immune to hangups. i.e. Signal SIGHUP will be ignored 
  * ```nohup```  - no hangup   
* search file content  
  * ```find . -name '*.js' -print | xargs grep reverse``` - searches current dir for all javascript files that contain the word reverse  
* General Info about the host machine
  * ```hostinfo``` - get host info
  * ```system_profiler``` - get details about this machine
  * ```hostname``` - get computer name
* Find and kill a process on specific port
  * ```lsof -i :$PORT```
  * ```kill -9 $PID_OF_PROCESS_FOUND_FROM_LSOF_COMMAND_ABOVE```
* Display process info for all ports
  * ```lsof -Pnl +M -i -cmd | grep -E "LISTEN|TCP|UDP"```
***  
**Command Substitution**  
* Use back ticks to return results of a command inside a command   
  * to open every java file in vim:  vim \`locate *.java\`
  * same thing though in split window:  vim -o \`locate.java\`   

**HomeBrew**  
* ```brew --help```
* ```brew command --help```
* List all installed Homebrew packages  
  * ```brew list```  
  * ```brew list --versions``` - shows versions
* Search brew for packages 
  * ```brew search package-name```
* Upgrade package
  * ```brew upgrade package-to-upgrade```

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
* ```route -n get default``` - get gateway.  



**Mac**  
* Turn screen off while keeping computer on  
  * ctl -> shift -> power button  
* Snip Tool for screen shots  
  * Simply click ```⌘ -> ⇧ -> 5``` or Command->Shift->5  

* Find large files and items in all versions of Mac OS X:
  * From the Mac OS Desktop, open any new Finder window
  * Hit Command+F to bring up Search
  * Click on “Kind” filter and select “Other”, then select “File Size” from the attribute list
  * Click on the second filter and choose “is greater than”
  * In the third space, enter the size to search for anything greater than (ex: 100) and choose either MB or GB as the final filter  

**Typing emojies**  
* Enter the following to bring up an emoji selection tool in any editor  
  * `Cmd Ctrl Spacebar` 
