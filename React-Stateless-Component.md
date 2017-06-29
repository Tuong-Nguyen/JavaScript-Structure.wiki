# Overview
* Stateless functional components are useful for dumb/presentation components
* Presentation components focus on the **UI** rather than **behavior**
* Get performance benefit
* Don't support state or life cycle method, the state should be managed by other "container" like **Redux**

Ref: [Why should use stateless functional component](https://hackernoon.com/react-stateless-functional-components-nine-wins-you-might-have-overlooked-997b0d933dbc)
# Usage
* Use arrow function, body of the function is jsx elements
```js
const SkiDayCount = (props) => (<div>{props.title}</div>) 
```
* Instead of the entire `props` object, we can specify what properties we want to use
```js
const SkiDayCount = ({title}) => (<div>{props.title}</div>) 
```
# When should use?
We use stateless component whenever possible, i.e when we don't need
* State
* Refs
* Lifecycle methods
* Child method (for performance, because we should **avoid nested function** in stateless component)
