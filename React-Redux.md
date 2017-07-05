# Dispatch to Props
There are 3 ways:
* Calling `dispatch` directly from `props`
* Use `mapDispatchToProps` manually mapping dispatch
* Mapping dispatch with `bindActionCreators`
## Calling `dispatch` directly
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
## Use `mapDispatchToProps` manually mapping dispatch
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
## Mapping dispatch with `bindActionCreators`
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
