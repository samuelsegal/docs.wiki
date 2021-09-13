# Notes on Angular
## Modules
* Lazy Loaded module using routes loadChildren() in routes configuration
* Eager loaded module using RouterModule.forChild() in the specified module imports decoration  

## Components
### Presentational Components
* Only presents data fed to it via @Input

### Smart Components
* Contains the services that get the data
* transforms the data to how we prefer to feed it to presentational components

Sometimes it is ok to mix smart and presentational in the same component

### @ViewChild & @ViewChildren
* get a reference to directives or native elements or QueryList<Component> from the components template only, not from parent or children components.

### Stateless Observable Services
* Not much to say, I think the idea is evident, I suppose the only at this point of learning is the idea of returning observables to the smart component in which we transform the observable in which the async directive is the subscriber in the HTML template. Very nice.

### Content Projection
* <ng-content></ng-content> displays content from inside you directive open / close tag
* use select=".classname || component || htmlElement" attribute to only project select elements

## NgRx 
* When should we use it?: https://ngrx.io/guide/store/why  

## References: 
💥 An amazing course to learn best practices - https://github.com/angular-university/reactive-angular-course