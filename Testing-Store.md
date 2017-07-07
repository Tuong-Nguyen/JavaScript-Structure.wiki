# Purpose
* Integration test
* Test Store's state
# Steps
## Create store with reducers and initial state
```jsx
const store = createStore(rootReducer, initialState);
```
## Create actions
```jsx
 const course = {title: 'Clean code'};
 const action = courseActions.createCourseSuccess(course);
```
## Dispatch actions
```jsx
store.dispatch(action);
```
## Assert output `state`
* `getState()`: get state from Store
```jsx
    const actual = store.getState().courses[0];
    expect(actual).toEqual(course);
```