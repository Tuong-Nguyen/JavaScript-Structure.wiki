React Router V4 has been broken three packages: `react-router`, `react-router-dom`, `react-router-native`.

For web development, we should use `react-router-dom`.

## Installation

Using npm:

`$ npm install --save react-router-dom`

## Usage

### Import components

```javascript
import {
    BrowserRouter as Router,
    Route,
    Link,
    Switch,
    Redirect,
    Prompt,
    NavLink} from 'react-router-dom';
```

### Basic Routes Example

```javascript
const Home = () => <h1>Home</h1>

const About = (props) => {
    console.log(props);
    return(
        <h1>About</h1>
    )
}

const Links = () => (
    <nav>
        <Link to="/">Home</Link>
        <Link to={{pathname: '/about'}}>About</Link>
        <Link replace to="/contact">Contact</Link>
        <Link to="/content">Content</Link>
    </nav>
)

const App = () => (
    <Router>
        <div>
            <Links />
            <Route path="/" component={Home} />
            <Route path="/about" component={About} />
            <Route path="/contact" render={() => <h1>Contact</h1>} />
            <Route path="/content" children={() => <h1>Content</h1>} />
        </div>
    </Router>
)

ReactDOM.render(<App />, document.getElementById('root'));

```

**The example above uses essential components for routing:**

`<Link> `: help to navigate between pages.

`<Router> `as `<BrowserRouter> `(for browser based projects): keeps track of the current location to keep UI in sync with the URL.

`<Route>`: renders some UI when the location's pathname ( a part of URL) matches with the route's path.

**There are three ways to render something with a `<Route>`:**

`<Route component>` : a React component.

`<Route render>`: allows for inline rendering by passing in a function.

`<Route children>`: likes render props but this will always be rendered, regardless of whether the route's path matches the current location

The element rendered be the <Route> will be passed a number of props. These will be:
 - `match`: object
 - `location`: object
 - `history`: object

The `props` of About component in the example above will includes these objects.


**Example for an URL matches a route:**

URL: `http://localhost:3000/about`

Location's pathname: `/about`

Route with path `/about` will render `About` component.