# Custom Theme
* Create a theme
* Use `<MuiThemeProvider />` to wrap the components we want to customize
## Create a Theme 
### Custom by Configuration Variables
* Base on the options received
```jsx
const theme = createMuiTheme({
  status: {
    danger: 'orange'
  }
});
```
#### Configuration Variables
* `createPalette({})`: https://material-ui-1dab0.firebaseapp.com/customization/themes#palette
* `createTypography()`: https://material-ui-1dab0.firebaseapp.com/customization/themes#typography
* Read more [theme variables](https://material-ui-1dab0.firebaseapp.com/customization/themes#the-other-variables)
### `overrides` injected style
Override default style of Button
```jsx
const theme = createMuiTheme({
  overrides: {
    MuiButton: {
      // Name of the styleSheet
      root: {
        // Name of the rule
        background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)'
        // ...
      }
    }
  }
});
```
## Apply Theme
```html
<MuiThemeProviver theme={theme}>
  <Component />
</MuiThemeProvider>
``` 
## Change Theme to Dark
The default theme is light. We can make a theme dark by setting `type` to `dark`
```jsx
const theme = createMuiTheme({
  palette: createPalette({
    type: 'dark', // Switching the dark mode on is a single property value change.
  }),
});
```
# Customize Component with Overrides
## One-time Situation
### Override with `className`
* Create a stylesheet
```jsx
const styleSheet = createStyleSheet('OverridesClassNames', {
  buttonStyle: {
    background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)'
  }
});
```
* Set `className` to this stylesheet from component's properties `props.classes.buttonStyle`
```jsx
function OverridesClassNames(props) {
  return (
    <Button className={props.classes.buttonStyle}>
      Button
    </Button>
  );
}
```
* Wrap with Higher-order Component (HoC) `withStyles`
```jsx
export default withStyles(buttonStyle)(OverridesClassNames);
```
* Example: https://material-ui-1dab0.firebaseapp.com/customization/overrides#overriding-with-class-names
### Override with `classes`
* Create a stylesheet with `classes` is documented as CSS API of the component 
   * Ex: [CSS API of Button](https://material-ui-1dab0.firebaseapp.com/component-api/button#css-api)
```jsx
const styleSheet = createStyleSheet('OverridesClasses', {
  root: {
    background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)'
  },
  label: {
     textTransform: 'capitalize',
  },
});
```
* Set `classes` to this stylesheet from component's properties `props.classes.CSSAPI`
```jsx
   <Button
      classes={{
        root: props.classes.root, // className, e.g. `OverridesClasses-root-X`
        label: props.classes.label, // className, e.g. `OverridesClasses-label-X`
      }}
    >
      Button
    </Button>
```
* Wrap with Higher-order Component (HoC) `withStyles`
```jsx
export default withStyles(styleSheet)(OverridesClasses);
```
* Example: https://material-ui-1dab0.firebaseapp.com/customization/overrides#overriding-with-classes
### Override with inline-style
* Create a style as set of rules
```jsx
const style = {
  background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)',
  borderRadius: 3,
  border: 0
};
```
* Set to `style` of component
```jsx
    <Button style={style}>
      {'inline-style'}
    </Button>
```
# Custom Component
Create a custom component that has the same theme with other material-ui components
## Access The Theme in Component
* Use Higher-order Component (HoC) `withTheme()`
```jsx
export default withTheme(ComponentWithTheme);
```
* Get the `theme` as a `property`
```jsx
function ComponentWithTheme(props) {
  const { theme } = props;
  const primaryText = theme.palette.text.primary;
  // ...
}
```
* [Color pallete](https://material-ui-1dab0.firebaseapp.com/style/color)