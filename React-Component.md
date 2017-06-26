# Create component
## Use `React.createClass()`
```js
const SkiDayCount = React.createClass({ })
```
> Methods are separated by commas
## Use ES6 class
```js
class SkiDayCount extends React.Component {}
```
> Methods are defined as functions
## Stateless functional component
* Stateless functional components are useful for dumb/presentation components
* Presentation components focus on the **UI** rather than **behavior**
* Get performance benefit
* Don't support state or life cycle method, the state should be managed by other "container" like **Redux**

Ref: [Why should use stateless functional component](https://hackernoon.com/react-stateless-functional-components-nine-wins-you-might-have-overlooked-997b0d933dbc)
### Usage
* Use arrow function, body of the function is jsx elements
```js
const SkiDayCount = (props) => (<div>{props.title}</div>) 
```
* Instead of the entire `props` object, we can specify what properties we want to use
```js
const SkiDayCount = ({title}) => (<div>{props.title}</div>) 
```
# Props
## Define prop in component tag
```jsx
render(<SkiDayCount total={50} powder={20} backcountry={10} goal={100} />
  , document.getElementById('root'));
```
* Get prop value. In component `render()` method
```js
this.props.total
```
## Default Props
### Use `defaultProps`
```jsx
SkiDayCount.defaultProps = {
  total: 50,
  powder:10,
  backcountry:15,
  goal:100
};
```
### Use ES6 default value
```jsx
export const SkiDayCount = ({total=50, powder=10, backcountry=15, goal=100}) => ()
```
# Add method to component
## Define
```jsx
  percentToDecimal(decimal) {
    return ((decimal * 100) + '%');
  }
  calcGoalProgress(total, goal) {
    return this.percentToDecimal(total/goal);
  }
```
## Invoke
In `render()` method
```jsx
  {this.calcGoalProgress(this.props.total, this.props.goal)}
```
## Watch in Browser console
`$r` is "this" in component, for example, to get `props` of component, we use `$r.props`
# React-icons
## Install
Use `npm`
```
npm install react-icons --save
```
## Usage
* Ref: https://gorangajic.github.io/react-icons/fa.html
* Import
```js
import SnowFlake from 'react-icons/lib/ti/weather-snow'
```
* Using
```jsx
<SnowFlake />
```
# Component list
* `SkiDayRow` component
```jsx
export const SkiDayRow = ({resort, date, powder, backcountry}) => (
    <tr>
      <td>{date.getDate()}/{date.getMonth()+1}/{date.getFullYear()}</td>
      <td>{resort}</td>
      <td>{powder ? <SnowFlake/> : null}</td>
      <td>{backcountry ? <Terrain/> : null}</td>
    </tr>
);
```
* Use `map((<item>, <index>) => ...)` to go through each item
```jsx
 {days.map((day, i) => <SkiDayRow key={i}
                                     resort={day.resort}
                                     date={day.date}
                                     powder={day.powder}
                                     backcountry={day.backcountry}
    />)}
```
* Every child component rendering from an array must has a **key** so that React knows what to update