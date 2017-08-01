# Container component structure
1. Constructor
   1. Initialize state
   1. Bind functions
1. Functions implementation
1. Render (markup, can move to child component)
1. PropTypes validation
1. Connect to Redux

## Map State to Props
Mapping Redux State to Props of component whenever the Redux State changes.

```javascript
// state: Redux state
// ownProps: component's props
function mapStateToProps(state, ownProps) {
    return {
        appState: state
    };
}
```

- Note: 
When mapStateToProps is CPU intensively, memoize (https://github.com/addyosmani/memoize.js) for performance (caching returned value when input does not change).

## Map Dispatch to Props
Map actions to Props of compoment for calling in handler.

There are 3 ways:
* Calling `dispatch` directly from `props`
* Use `mapDispatchToProps` manually mapping dispatch
* Mapping dispatch with `bindActionCreators`

### Calling `dispatch` directly
* `connect` function
```js
export default connect(mapStateToProps)(CoursesPage);
```
* Trigger the dispatch 
```js
  onClickSave(){
    this.props.dispatch(courseActions.createCourse(this.state.course));
  }
```
* Add validation
```js
CoursesPage.propTypes = {
  dispatch: PropTypes.func.isRequired,
  // ...
}
```
### Use `mapDispatchToProps` manually mapping dispatch
**This is a preferred way in 3 options. The main reason is that all the actions are defined explicitly in `props`**

* `mapDispatchToProps`
```js
function mapDispatchToProps(dispatch) {
  return {
    createCourse: course => dispatch(courseActions.createCourse(course))
  }
}
```
* `connect` function
```js
export default connect(mapStateToProps, mapDispatchToProps)(CoursesPage);
```
* Trigger the dispatch 
```js
  onClickSave(){
    this.props.createCourse(this.state.course);
  }
```
* Add validation
```js
CoursesPage.propTypes = {
  createCourse: PropTypes.func.isRequired,
  // ...
}
```
### Mapping dispatch with `bindActionCreators`
* Import `bindActionCreators` from `redux`
```js
import {bindActionCreators} from 'redux';
```
* `mapDispatchToProps`
```js
function mapDispatchToProps(dispatch) {
  return {
    actions: bindActionCreators(courseActions, dispatch)
  }
}
```
* `connect` function
```js
export default connect(mapStateToProps, mapDispatchToProps)(CoursesPage);
```
* Trigger the dispatch 
```js
  onClickSave(){
    this.props.actions.createCourse(this.state.course);
  }
```
* Add validation, `actions` is **object**
```js
CoursesPage.propTypes = {
  actions: PropTypes.object.isRequired,
  // ...
}
```

# Entry Point

```javascript
// Create Redux store and configure it with reducers
const store = configureStore();

// Provider component sends store to its children through props
ReactDOM.render(
<Provider store={store}>
    <app />
</Provider>
```