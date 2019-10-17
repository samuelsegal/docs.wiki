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