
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

async fetchResource = resource => {
  const res = await axios.get(''posts');
  setResources(res.data);
}

useEffect(() = {
    //RULE: fetchResource must be as separate function as it makes an async / await call.
    fetchResource(resource); 

    //Or it can be declared here is an IIFE
    (async resource => {
      const res = await axios.get(''posts');
      setResources(res.data);
    })(resource);

}, [resource]);
```

#### Same as 
```
async fetchResource = resource => {
  const res = await axios.get(''posts');
  this.setData(res.data);
}
componentDidUpdate(prevProps){
  if(prevProps.resource !== props.resource){    
    fetchResource(props.resource);
  }
}
``` 

#### To make this into a reusable function, seperate it out to its own file.
```
import {useState, useEffect} from 'react';
import axios from 'axios'
const userResources = resource => {
  const [resources, setResources] = useState([]);
  useEffect(() = {
    //Or it can be declared here is an IIFE
    (async resource => {
      const res = await axios.get(''posts');
      setResources(res.data);
    })(resource);

  }, [resource]);
  return resources;
};
export default useResources;
```

* useContext - allows a functional component to use the context system.  
* useRef - allows a functional component to use the rtef system.  
* useReducer - allows a functional component to store data through a reducer.  

Note: async methods must not be called directly in useEffect, they must be a separate function  that is called.  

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