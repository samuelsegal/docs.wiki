# VSCode  

#### Debugging Node for Typescript   
* Click on debug icon in left menu.  
* Click on Add configuration @ the top of debug view.  
* Add the following to launch configuration @ .vscode/launch.json. It should go under ```"configurations": [```  
```
{
	"name": "Current TS File",
	"type": "node",
	"request": "launch",
	"args": ["${relativeFile}"],
	"runtimeArgs": ["--nolazy", "-r", "ts-node/register"],
	"sourceMaps": true,
	"cwd": "${workspaceRoot}",
	"protocol": "inspector"
},
``` 
* This adds a Current TS File configuration to configuration drop down.
* Press play button with this configuration selected. It will debug the current open Typescript file.  
