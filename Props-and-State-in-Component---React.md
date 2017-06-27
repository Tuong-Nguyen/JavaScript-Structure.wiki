## Components
Components let we split the UI into independent, reusable pieces. They are like JavaScript functions which accept inputs (called "props") and return elements describing what should appear on the screen.

**Define a component using ES6 class**:

```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
**Rendering a component**

In order to render a component, we use ReactDom.render(content, container) method.
 - content: component with passing inputs.
 - container: the element contains the content of component.

```javascript
const content = <Welcome name="Sara" />;
ReactDOM.render(
  content,
  document.getElementById('root')
);
```
In the `content `variable, `Welcome `is name of component and input is "Sara" assigned to `name `property.

And in the `Welcome `component, value of input will be got by `{this.props.name}`.

Our `Welcome` component returns a `<h1>Hello, Sara</h1>` element as the result and put it into `root `element.


## Props

Props is short for "properties". They are passed to component, similar to how an argument is passed to a function.

For example: pass a property `name` with value "Sara" to Welcome component.

```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello {this.props.name}</h1>;
  }
}

const element = <Welcome name="Sara" />;
```

Also, a component can have default props.
```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello {this.props.name}</h1>;
  }
}

Welcome.defaultProps = {
  name: "world",
};
```
If `Welcome `is called without a name like this : `const element = <Welcome />` 

it will simply render `<h1> Hello world</h1>` using default props.