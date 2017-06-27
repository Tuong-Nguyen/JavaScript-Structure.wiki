* Navigation
* Keep UI in sync with the URL
# Install
```
npm install --save react-router
```
# Router
* It's component that does not create DOM itself, but to coordinate other components that do.
* `history` property has 2 options: `hashHistory` and `browserHistory`
```jsx
<Router history={hashHistory}>
  ...
</Router>
```
## `hashHistory`
* For static page
* When using hash history, you’ll see an extra item in your query string that looks something like `_k=123abc`. This is a key that history uses to look up persistent state data in `window.sessionStorage` between page loads
## `browserHistory`
For dynamic page, using it, we must have a server. [Read more](https://reacttraining.com/react-router/web/api/BrowserRouter)
# Route
* Takes 2 properties `path` and `component`
* When a path matches the `path` given to the `<Route>` component, it will return the `component` specified.
```jsx
<Route path="/" component={App}/>
```
## `path`
* `path`: an Express-style string, an array of strings, or a regular expression.
* Be understood by [path-to-regexp](https://www.npmjs.com/package/path-to-regexp) package
```jsx
<Route path="/" component={App}>
  // Route has path as parameter
  <Route path=":filter" component={App}/>
</Route>
```
### Getter
* Get `path`
```jsx
  this.props.location.pathname
```
* Get parameter
```jsx
  this.props.params.filter
```
