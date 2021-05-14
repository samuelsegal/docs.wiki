### Create a local project for demonstration / practice purposes
* Create a project directory: ```mkdir rxjs-demo```
* change dir to project: ``` cd rxjs-demo```
* ```npm init```
* ```npm install ---save-dev rxjs```
* create src/ directory: ```mkdir src```
* Install server and babel to serve web pages to browser: 
  * ```npm install --save-dev babel-loader @babel/core @babel/preset-env webpack webpack-cli webpack-dev-server```  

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