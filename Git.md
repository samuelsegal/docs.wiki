### Git Notes  
### Git commands  
* ```git diff HEAD  --name-only``` - lists uncommitted files  
* ```git status```  - displays current status  

***
### Push new branch  
* ```git checkout -b <branch>```  
* ```git push -u origin <branch>```  

***
### Clear public history  
Basically, create a temp branch, delete the original branch and rename temp branch with no history to master.    
* ```git checkout --orphan temp_branch```  
* ```git add -A```  
* ```git commit -m 'clearing history'```  
* ```git branch -D master```  
* ```git branch -m master```  
* ```git push -f origin master```  
I believe the following line is required if you want to simply use git pull and git push rather than git pull origin master and git push origin master. It maybe that the above command  could only be ```git push -f```. However I did not test to make sure yet.  
* ```git push --set-upstream origin master```  

***  
removing git cached
*  Unstage and remove paths to your file from index recursively.  
*  Add all your files back in to index following .gitignore rules.  
*  Commit all your files back to the index.  
   
```
git rm -r --cached .    
git add .    
git commit -m ".gitignore is now working"  
```  
  
pull, push  
```  
git pull
git push
```  
***  
* Adding new sshkey with new passphrase  
```
Remove your SSH public/private keys:

rm ~/.ssh/id_rsa*
Recreate the keypair, choosing a new passphrase:

ssh-keygen -t rsa -f ~/.ssh/id_rsa
Add the newly created private key to your OS X Keychain to store the passphrase and manage unlocking it automatically:

ssh-add -K ~/.ssh/id_rsa
Copy the public key to the OS X clipboard for adding to web services like GitHub, etc.

cat ~/.ssh/id_rsa.pub | pbcopy
Add your newly created public key to the ~/.ssh/authorized_keys file of the remote server. Be sure to ensure the correct permissions of both the remote ~/.ssh folder (700) and ~/.ssh/authorized_keys (600). You may want to investigate using ssh-copy-id to ease this process.
```