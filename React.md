# Development environment
## Project Seed
https://github.com/Tuong-Nguyen/JavaScript-Structure/tree/master/ReactReduxStarter
## Browser tools
* [Chrome React Devtool](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)
* [Firefox React Devtool](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
* [Chrome Redux Devtool](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en)
* [Firefox Redux Devtool](https://addons.mozilla.org/en-US/firefox/addon/remotedev/)
## Libraries
* Install `sass-loader`
```cmd
npm install sass-loader node -sass --save-dev
```

# React Overview
## What is React?
* A library for user interfaces
* Component displays changed data over time
* Components are reusable
* React Native for mobile
* [React Documents](https://facebook.github.io/react/docs/hello-world.html)
### Efficient rendering with React
React renders DOM faster using DOM diffing. DOM diffing:
* Compares rendered content with the new UI changes
* Makes only the minimal changes necessary
* Compare javascript objects
* Writing and reading DOM faster
# Usage
> Note: React scripts must be included **after** the container
* Create an element
```JSX
React.createElement(
    <name of element>,
    {<element attributes>},
    <content of element>
);
```
**EX:**
```JSX
const title = React.createElement(
    'h1',
    {id: 'title', className: 'header'},
    'Hello World!');
```
* Render element to DOM
```JSX
 ReactDOM.render(<name of element to render>, <where to render>);
```
**EX:**
```JSX
 ReactDOM.render(
     <h1 id='title' className='header'>
         Hello World!
     </h1>,
     document.getElementById('react-container')
 );
```
> Note: Above example JSX, **JSX = javascript + xml**
# Component
## Create component
### Use `React.createClass()`
```js
const SkiDayCount = React.createClass({ })
```
> Methods are separated by commas
### Use ES6 class
```js
class SkiDayCount extends React.Component {}
```
> Methods are defined as functions
### Stateless functional component
* Stateless functional components are useful for dumb/presentation components
* Presentation components focus on the **UI** rather than **behavior**
* Get performance benefit
* Don't support state or life cycle method, the state should be managed by other "container" like **Redux**

Ref: [Why should use stateless functional component](https://hackernoon.com/react-stateless-functional-components-nine-wins-you-might-have-overlooked-997b0d933dbc)
#### Usage
* Use arrow function, body of the function is jsx elements
```js
const SkiDayCount = (props) => (<div>{props.title}</div>) 
```
* Instead of the entire `props` object, we can specify what properties we want to use
```js
const SkiDayCount = ({title}) => (<div>{props.title}</div>) 
```
## Props
### Define prop in component tag
```jsx
render(<SkiDayCount total={50} powder={20} backcountry={10} goal={100} />
  , document.getElementById('root'));
```
* Get prop value. In component `render()` method
```js
this.props.total
```
## Add method to component
### Define
```jsx
  percentToDecimal(decimal) {
    return ((decimal * 100) + '%');
  }
  calcGoalProgress(total, goal) {
    return this.percentToDecimal(total/goal);
  }
```
### Invoke
In `render()` method
```jsx
  {this.calcGoalProgress(this.props.total, this.props.goal)}
```
### Watch in Browser console
`$r` is "this" in component, for example, to get `props` of component, we use `$r.props`