## Project Architecture

### Unidirectional data flow 
Redux architecture revolves around a strict unidirectional data flow.
![](https://miro.medium.com/max/1400/1*VxWA0VFZq4NZG1mI20PYDw.png)

* Component handles an event and dispatches an action
* Redux calls the reducer functions
* Related reducer function updates the state
* Containers that are listening for the change of that state slice, gets notified
* Containers updates Component with the new state and props
* Component gets re-rendered if props are changed

Thanks to [[this article](https://itnext.io/scalable-redux-architecture-for-react-projects-with-redux-saga-and-typescript-f6afe1dece9b)]