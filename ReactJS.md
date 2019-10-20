
## State 
* Only usable in class components other than through hooks.
* 'State' is a JS object that contains data relevant to a component.  
* Updating state on a component causes component to rerender.
* state must be initialized when a component is created. 
* Can only be updated via setState({}).
  
## Controlled Elements
* state of the html element is saved in the state object.
* Flow  
  1) user types in input
  2) callback gets invoked   
  3) call setState with new value  
  4) component re-renders with value of updated state object's value  

## Higher Order Components (HOC)  
#### Steps to Building a HOC  
* Write the logic you want to reuse in a component  
* Create a HOC file and add the HOC scaffold  
* Move the reusable login into the HOC  
* Pass props/config/behavior through to the child  

## Middle Ware  
* works similar to the filter chain in servlets  
* Intercepts actions before they are sent to the reducer  

## Hooks  
* Provides a system to harbor reusable logic amongst functional components.  
* makes state available to functional components, otherwise functions components have no state.  
* provides access to lifecycle methods.  

#### Hooks made available from react hook system
* useState - allows a functional component to use component-level state.  
* useEffect - allows a functional component to use life-cycle methods.  
```
/** 
* Below is similar to componentDidUpdate and ComponentDidMount. 
* The resource is a prop, passing the prop as second parameter is similar 
* to using `prevProps` to compare with updated prop. This is required to 
* avoid endless loop of re-rendering
*/

const [resource, setResources] = useState('resource');
useEffect(() = {
    const res = fetchResource(resource);
    setResources(resource);
}, [resource]

// Same as 
componentDidUpdate(prevProps){
  if(prevProps.resource !== props.resource){
    const res = fetchResource(props.resource);
    setState({resource: res});
  }
}
``` 
* useContext - allows a functional component to use the context system.  
* useRef - allows a functional component to use the rtef system.  
* useReducer - allows a functional component to store data through a reducer.  

## Random Notes 
 - Prefer ```npx create-react-app app``` in place of npm global install of create-react-app app. npx provides the latest libraries and is less like to have dependency conflicts.  

### Absolute Path configuration  
* create .env file in root dir and add ```NODE_PATH=src/```  
* for type script add the following to tsconfig.json  
```
{
  "compilerOptions": {
    "baseUrl": "src"
  },
  "include": [
    "src"
  ]
}
```