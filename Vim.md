# Vi Commands  

### Page up and down  
```
ctl b - Move back one full screen
ctl f - Move forward one full screen
ctl d - Move forward 1/2 screen
ctl u - Move back (up) 1/2 screen
```  

## Random commands for common desire   
* ```:%s/search_string/replacement_string/g``` - Global search & replace  
* ```gg dG``` - Delete all lines in a file. gg brings you to first line, dG deletes to the last line.  
* ```:1,$d``` - Delete all lines in a file.  
* ```vim *.java``` -> ```:next``` OR shorthand version ```:n``` - vim *.java opens all the java files in a directory, :next or the shorthand version :n opens the next file sequentially.  
* ```:argadd secondFile.txt``` -> ```:argdo vs ``` - Opens the second file in vertical split mode.  
  * ```:argdo sp``` - Horizontal split.  
  * ```:argdo tabe``` - Tabs.  
* ```G``` - Move cursor to last line of file  
* ```:10,304w >> file.scss``` copies lines 10 - 304 of current file to file.scss  
 