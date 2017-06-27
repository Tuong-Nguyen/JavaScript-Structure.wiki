React Router is a routing library for React. It enables us to map a URL to components.

**Installation**

`npm install --save react-router`

**Usage**

Import essential components and use them.

```javascript
import { Router, Route, hashHistory } from 'react-router';

render(
  <Router history={hashHistory}>
    <Route path="/" component={App}/>
    <Route path="list-days" component={App} />
    <Route path="add-day" component={App} />
    <Route path="*" component={Whoops404}/>
  </Router>,
  document.getElementById('react-container')
)
```
`Router `component would route URL to `Route `component that has the path attribute matching with the path of URL. And the component in that `Route `component would be instantiated and rendered.

**Using route parameters**

React Router could understand parameters in URL by using the following declarations:

 - Declaring within the path attribute of Route component

```javascript
<Route path="list-days(/:filter)(/:test)" component={App} />
```
 - Declaring child Routes within Route component

```javascript
<Route path="list-days" component={App} >
     <Route path=":filter" component={App} >
         <Route path=":order" component={App} />
     </Route>
</Route>
```
Considering the URL: https://localhost/list-days/red/yellow/

As declarations and URL above, we would have two parameters as following:
 - `filter `= "red"
 - `order `= "yellow"

And parameters are optional 

Getting parameters and path

In the components, we could get parameters and path in the URL by props

```javascript
pathname = this.props.location.pathname;
filter = this.props.params.filter;
order = this.props.params.filter;
```