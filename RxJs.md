### [[Create a local project for demonstration / practice purposes| Create a RxJs project]] 

### Observables:
* Not the data itself but an object that watches data of interest.
* Lazy Push Collections of Multiple Values ( Hollywood Principal) 
  * Pull (non reactive): Consumer determines when to receive data from data producer
  * Push (reactive): producer determines when to send data to consumer (Hollywood Principal - Don't call us, we'll call you )
* Create:
* Subscribe:
* Execute:
* Dispose:
* Methods available as an observable
  * next - executed when the date this observable is watching changes
  * complete - 
  * error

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