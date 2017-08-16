> Recompose is a React utility belt for function components and **[higher-order components](React-Higher-Order-Components-(HOCs))**. Think of it like lodash for React.
# Install
```
npm install recompose --save
```
# Common HOCs and utilities
* **`withState()`: Help the react component stays dumb but has ability to use `state`**
* **`withHandlers()`: Avoids create new handler on every render.**
* **`compose(HOCs)`: Use to compose *multiple* higher-order components into a *single* higher-order component**
## `withState()`
```jsx
withState(
  stateName: string,
  stateUpdaterName: string,
  initialState: any | (props: Object) => any
): HigherOrderComponent
```
* Add 2 prop to `props` of base component:
   * a state value that has state name is `stateName`
   * a function that has name is `stateUpdaterName` to update the state value 
* The state updater has 2 signatures:
```jsx
stateUpdater<T>((prevValue: T) => T, ?callback: Function): void
stateUpdater(newValue: any, ?callback: Function): void
```
### Example
```jsx
const enhance = withState('counter', 'setCounter', 0);
const Counter = enhance(({ counter, setCounter }) =>
  <div>
    Count: {counter}
    <button onClick={() => setCounter(n => n + 1)}>Increment</button>
    <button onClick={() => setCounter(n => n - 1)}>Decrement</button>
  </div>
);
```
## `withHandlers()`
```jsx
withHandlers(
  handlerCreators: {
    [handlerName: string]: (props: Object) => Function
  } |
  handlerCreatorsFactory: (initialProps) => {
    [handlerName: string]: (props: Object) => Function
  }
): HigherOrderComponent
```
* Handlers are expected a map of **higher-order functions**
```jsx
withHandlers({
  onChange: props => event => {
    //...
  },
  onSubmit: ...
})
```
### Example
```jsx
const addCounting = compose(
  withState('counter', 'setCounter', 0),
  withHandlers({
    increment: props => () => props.setCounter(n => n + 1),
    decrement: ({ setCounter }) => () =>  setCounter(n => n - 1),
    reset: ({ setCounter }) => () => setCounter(0)
  })
)
const Counter = addCounting(({ counter, increment, decrement, reset }) =>
  <div>
    Count: {counter}
    <br/>
    <button onClick={increment}>Increment</button>
    <button onClick={decrement}>Decrement</button>
    <button onClick={reset}>Reset</button>
  </div>
);
```