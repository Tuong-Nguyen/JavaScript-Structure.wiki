# Libraries
* Mocha
* Expect
* Enzyme
# What to test
* Markup
* Behavior
# Steps
## Export unconnected component
* Container component has 2 parts: unconnected component and default exported connect
* Need export the unconnected component to test
```jsx
export class ManageCoursePage extends React.Component {}
```
## Mount the unconnected component
* `mount`: A method that re-mounts the component. This can be used to simulate a component going through an unmount/mount lifecycle.
* Ref: http://airbnb.io/enzyme/docs/api/ReactWrapper/mount.html

```jsx
const wrapper = mount(<ManageCoursePage {...props}/>);
```
