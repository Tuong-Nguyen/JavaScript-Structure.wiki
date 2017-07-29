# Concepts
3 principles:
* ONE immutable **Store** (unidirectional)
* **Actions** trigger the changes
* **Reducers** update state
## Actions
* Actions are plan JavaScript objects
* Must have a `type` property that indicates the type of action being performed.
```jsx
rateCourse(rating) {
  return { type: RATE_COURSE, rating: rating };
}
```
* `rateCourse(rating) {...}`: Action creator
* `{ type: ..., ...}`: Action
## Store
* 1 Store
* Single responsibility: store data
### Create Store
```jsx
let store = createStore(reducer);
```
### Store API
* `store.dispatch(action)`: Dispatches an action. This is the only way to trigger a state change.
* `store.subscribe(listener)`
* `store.getState()`: Returns the current state tree of your application. It is equal to the last value returned by the store's reducer.
* `replaceReducer(nextReducer)`
## Reducers
[Redux Reducers](Redux-Reducers)
# Redux Flow
![Redux flow](https://camo.githubusercontent.com/5aba89b6daab934631adffc1f301d17bb273268b/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6d656469612d702e736c69642e65732f75706c6f6164732f3336343831322f696d616765732f323438343535322f415243482d5265647578322d7265616c2e676966)
# State must be Immutable
* Clarity
* Performance
* Amazing debugging
   * Time-travel debugging
   * Undo/Redo
   * Turn off individual actions
   * Play interactions back

Use Immutable.js (https://facebook.github.io/immutable-js/) for ensuring Immutable