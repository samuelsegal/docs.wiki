### Create a local project for demonstration / practice purposes
* create a project directory: ```mkdir rxjs-demo```
* change dir to project: ``` cd rxjs-demo```
* ```npm init```
* ```npm install ---save-dev rxjs```
* create src/ directory: ```mkdir src```
* install server and babel to serve web pages to browser: 
  * ```npm install --save-dev babel-loader @babel/core @babel/preset-env webpack webpack-cli webpack-dev-server```  
* create a web pack config file: ```vim webpack.config.js``` 
```
var path = require('path');
module.exports = {
	entry: {
		app: './src/testrx.js',
	},
	output: {
		path: path.resolve(__dirname, 'dev'),
		filename: 'main_bundle.js',
	},
	mode: 'development',
	module: {
		rules: [
			{
				test: /\.(js)$/,
				include: path.resolve(__dirname, 'src'),
				loader: 'babel-loader',
			},
		],
	},
};

```
* add publish script to package.json which will run webpack server:  
```
{
  "name": "rxjs-demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "publish":"webpack && webpack serve",  
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "@babel/core": "^7.14.2",
    "@babel/preset-env": "^7.14.2",
    "babel-loader": "^8.2.2",
    "esm": "^3.2.25",
    "rxjs": "^7.0.1",
    "webpack": "^5.37.0",
    "webpack-cli": "^4.7.0",
    "webpack-dev-server": "^3.11.2"
  }
}

```
* add a inde.html file to root dir of project:  
```
<DOCTYPE html>  
<html lang="en">  
    <body>  
      <h2>Hello Reactive Functionalities ;)</h2>  
    </body>  
</html>  

```


### Observables:
* Lazy Push Collections of Multiple Values ( Hollywood ) 
  * Pull: Consumer determines when to receive data from data producer
  * Push: producer determines when to send data to consumer (Hollywood Principal - Don't call us, we'll call you )
* Create:
* Subscribe:
* Execute:
* Dispose:

### Hot / Cold Observables: 
* Cold - observable creates producer - Used if you do not want to produce data if there is no subscriber
```
const cold = new Observable((observer) => {
  const producer = new Producer();
  //have observer listen to producer here
});
```
* Hot observable closes over the producer - Used when subscribing more than once to shared resource or when you do not want to re-create web-socket connection or repeat concurrently the same http request.
```
const producer = new Producer();
const hot = new Observable((observer) => {
  //have observer listen to producer here
});
```


### Subjects - Both an observable and observer.
* Subject
* BehaviorSubject
* ReplaySubject
* AsynSubject