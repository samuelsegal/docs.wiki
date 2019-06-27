### Git Notes  
***  
clear git history, helps when by accident you may have publicized an api key:   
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