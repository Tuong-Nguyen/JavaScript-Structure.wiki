* [React Component](React-Component)
* [Stateless Component](React-Stateless-Component)
* [Props and State](Props-and-State-in-Component---React)
* [2-way function binding](2-way-Function-binding)
* [Component life cycle](React-Component-Life-cycle)
* [Refs](React-refs)
* Router
   * [Router Brief](React-Router)
   * [Router More details](Router-in-React)
* [Steps to create a React page](Steps-for-creating-a-React-page)
* [UI Development with StoryBook](UI-Development-with-StoryBook)

# Development environment
## Project Seed
https://github.com/Tuong-Nguyen/JavaScript-Structure/tree/master/ReactReduxStarter
## [Debug-React-with-WebStorm](Debug-React-with-WebStorm)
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
