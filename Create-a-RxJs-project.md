## Set up environment

### Note: Below steps are missing required steps from https://webpack.js.org/guides/output-management/#preparation  
* Below needs to be updated. Just follow following guides @ https://webpack.js.org/guides
  * Getting started
  * Output Management
  * and Development

* NOTE: node version is 16 during documentation, things seem to change often, be wary
* create a project directory: ```mkdir rxjs-sandbox```
* change dir to project: ``` cd rxjs-sandbox```
* ```npm init -y```
* ```npm install webpack webpack-cli --save-dev```
* ```npm install -D webpack-dev-server```
* ```npm install --save-dev babel-core babel-loader babel-preset-env```  
* ```npm install ---save rxjs```
* create src/ directory: ```mkdir src```
* create dist directory ```mkdir dist```
* create dist/index.html
* create src/index.js

* modify package.json scripts section:
```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack",
    "publish": "webpack && webpack serve"
  },
```

* create a web pack config file: ```vim webpack.config.js``` 
```
const path = require('path');

module.exports = {
	entry: './src/index.js',
	output: {
		filename: 'main.js',
		path: path.resolve(__dirname, 'dist'),
	},
};

```
* ```npm run build``` - Note: this executes ```npx webpack --config webpack.confi.js``` behind scene
* ```npm run publish```

References:
* https://webpack.js.org/guides/

