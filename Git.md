### Git Notes  
### Git commands  
* ```git diff HEAD  --name-only``` - lists uncommitted files  
* ```git diff --name-status master..staging``` - diff between to branches --name-status option shows names of files that diff only rather than full diff
* ```git status```  - displays current status  
* ```gitk``` - git tool kit  
* ```git rev-parse HEAD``` displays SHA for current commit.  
* ```git log``` - dispays details including SHA's for all commits.  

***
### Branching  
* ```git branch -a``` - returns alit of all available branches, local and remote.  
* Display creation date for branch.  
  * ```git show --summary `git merge-base foo master```  
  * ```git reflog --date=local | grep foo```  
##### Push new branch  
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
Adding a previously tracked file to .gitignore  
* for a file execute ```git rm --cached file```
* for a folder execute ```git rm -r --cached folder```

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

# From the Source: 
```
These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   branch     List, create, or delete branches
   checkout   Switch branches or restore working tree files
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```