## Redux Cycle  
Action Creator → Action → dispatch → Reducers → State  

## Typical Component Data Loading Process
* Component gets rendered
* Component's componentDidMount lifecycle method is called
* we call action creator from component did mount
* action creator uses axios (or some other...) to make api request
* api responds with data
* action creator returns an action with the fetched data as payload
* some reducer sees the action, returns the data off the payload
* the updated state causews redux/react-redux causes react app to ere-render

## Redux Thunk  
Allows an action creator to return either an action object with a type and optional payload or a function. If it is a function it will invoke the function with the dispatch and getState functions which will then eventually return the action object in which it passes on to the reducers as normal. Redux thunk allows us to return async/await functions, otherwise an error will be thrown saying that actions must be objects with a type property.  So instead of returning an action object from our action creator we will return an async / await function that accepts a dispatch and getState function. We can then wait four our api response, and call dispatch with our action object {type: 'type', payload: 'optional payload'} which will then propagate to reducers.  
#### Example redux thunk async / await action creator
```
export const fetchPosts = () => {
  return async function(dispatch, getState){
    const response = await axios.get('/posts');
    dispatch({ type: 'FETCH_POSTS', payload: response.data });
  }
};  
```
Or ESNext syntax shortened version:  
```
export const fetchPosts = () => async dispatch => {
  const response = await axios.get('/posts');

  dispatch({ type: 'FETCH_POSTS', payload: response.data });
};
```  

## Reducers  
* Must return a value. anything other than undefined. 
* Produces state or data to be used inside of your app using only previous state and the action.
* Must not reach out 'out of itself' to decide what value to return.
* Must not mutate its input state arg.    

#### Typical Reducer example: 
```
export default (state = [], action.payload) => {
  switch(action.type){
    case 'FETCH_POSTS': 
      return {...state, action.payload};
    case 'DELETE_POST': 
      return {...state, state.posts.filter(post => post.id !== action.payload)};
    default: return state;
  }
}
```

### References
* https://github.com/reduxjs/redux  