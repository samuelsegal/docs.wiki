### [[Create a local project for demonstration / practice purposes| Create a RxJs project]] 

## A Reactive Program - Data flows, programs react. Super fun!! Brings code to life. 😉
* a 2 way conversation with everything desired anyway preferred.  
* device(mouse, keyboard, headphones) talks to whatever desired, and listens to whatever desired or configured or overridden with endless possibilities.

### Streams
* values or event emitted over time. 

### Observable:
* Represents a Stream of data.
* Not the data or event itself but an object that watches data or even t of interest.
* Observables subscribe, unsubscribe to this data of interest.
* Lazy Push Collections of Multiple Values ( Hollywood Principal) 
  * Pull (non reactive): Consumer determines when to receive data from data producer
  * Push (reactive): producer determines when to send data to consumer (Hollywood Principal - Don't call us, we'll call you )
* Create:
* Subscribe:
* Execute:
* Dispose:
* Methods available as an observable
  * next - executed when the data or event this observable is watching changes
  * error - If data or event emitted to next method errors, this error method is run
  * complete - 

### Hot / Cold Observables: 
* Cold - observable creates producer - Used if you do not want to produce data if there is no subscriber.
  * an Observable which will do nothing by itself. Somebody has to subscribe to it to start its execution. 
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


### Subjects - Both an observable and observer. An observer that can emit values.
* Subject
* BehaviorSubject -Subject that includes an initial value which is the latest emission. stores latest emitted value in memory, so any new subscription's regular get the latest value on subscription
* ReplaySubject
* AsynSubject

### Creation Functions
* of - emits values
* from - converts arrays, promises, iterables into observable
* fromEvent - fr
* interval / timer
* forkJoin - useful for waiting for result of a couple http calls
* combineLatest

## Operators

### Flattening Operators - create new inner subscriptions to provided observables based on next notifications from source
* concatMap - will execute every inner subscription in order received. If one subscription never completes the following emission will never create a new subscription.
* switchMap - cancels inner subscription when a new notification is emitted. good for get requests. There is always only 1 inner subscription which is from the latest emission or notification from source stream of data.
* mergeMap - subscriptions happen concurrently from all emissions as received. No definite order. make sure each inner subscriptions complete. could cause memory leak
* exhaustMap