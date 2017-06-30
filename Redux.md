# Concepts
3 principles:
* ONE immutable **Store** (unidirectional)
* **Actions** trigger the changes
* **Reducers** update state
## Reducers
* It's a function takes **state** and **action** and returns **new state**
```jsx
function myReducer(state, action) {
  switch (action.type) {
    case 'INCREMENT_COUNTER':
      return(Object.assign(
        {},
        state,
        {counter: state.counter + 1}
      ))
  }
}
```
* 1 Store. Multiple Reducers

![reducers](https://github.com/Tuong-Nguyen/JavaScript-Structure/blob/master/reducers.JPG)
* **All** Reducers are called on each dispatch

### Forbidden in Reducers
* Mutate arguments
* Perform side effects
* Call non-pure function
# Redux Flow
![Redux flow](https://image.slidesharecdn.com/reactreduxintroduction-151124165017-lva1-app6891/95/react-redux-introduction-33-638.jpg?cb=1448383914)
# State Immutable
* Clarity
* Performance
* Amazing debugging
   * Time-travel debugging
   * Undo/Redo
   * Turn off individual actions
   * Play interactions back