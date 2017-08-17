# Breakpoints

* For optimal user experience, material design interfaces need to be able to adapt their layout at various breakpoints. Material-UI uses a simplified implementation of the orignal specification.

* Each breakpoint matches with a fixed screen width:
```
xs, extra-small: 360dp
sm, small: 600dp
md, medium: 960dp
lg, large: 1280dp
xl, xlarge: 1920dp
```
# Grid
* Material design’s responsive UI is based on a 12-column grid layout. This grid creates visual consistency between layouts while allowing flexibility across a wide variety of designs.
* Grid component have some arguments: 
> `container` is an boolean argument which specify an container grid(same div container).
> breakpoint( xs={12} or xs={4} or md={7}...) which will specify grid width on the row. An row  have 12 columns.
> `direction` is an string argument which defines the flex-direction style property. It is applied for all screen sizes..
direaction values:
```
 'row' (default)
 'row-reverse'
 'column'
 'column-reverse'
```
> `justify` is string argument which defines the justify-content style property. It is applied for all screen sizes.
justify values:
```
 'flex-start' (default)
 'center'
 'flex-end'
 'space-between'
 'space-around'
```
> `align` is string argument which defines align-items style property. It's applied for all screen sizes.
justify values:
```
 'flex-start' 
 'center'
 'flex-end'
 'stretch' (default)
 'baseline'
```
> 'wrap' is string argument which defines the flex-wrap style property. It's applied for all screen sizes.
wrap values:
```
'nowrap' 
 'wrap' (default)
 'wrap-reverse'
```
> `spacing` (union: 0, 8, 16(default), 24, 40). It defines the space between the type item component. It can only be used on a type container component.
> `hidden` if use it the grid component will be hidden or show at the specified breakpoint.
hidden value:
```javascript
{ xsDown: true
}
```
the `xsDown` is hiddenProps which will be described at the Hidden component.
```javascript
   <Grid container>
      <Grid xs={12}>
        <div style={{backgroundColor: "#ff3a45"}} >
          <span>12</span>
        </div>
      </Grid>
      <Grid xs={8}>
        <div style={{backgroundColor: "#86ffaf"}} >
          <span>8</span>
        </div>
      </Grid>
      <Grid xs={4}>
        <div style={{backgroundColor: "#123fff"}} >
          <span>4</span>
        </div>
      </Grid>
    </Grid>
```
* The `Grid` compent definee 2 types of grid row: `full-width` and `centered`.
** `full-with` grid row is an grid which is defines with more then 1 breakpoint
```javascript
     <Grid xs={12} sm={6} lg={3}>
        <div style={{backgroundColor: "#ff3a45"}} >
          <span>12</span>
        </div>
      </Grid>
```
** `centered` grid row is an grid which is defines with only 1 breakpoint
```javascript
     <Grid xs={12}>
        <div style={{backgroundColor: "#ff3a45"}} >
          <span>12</span>
        </div>
      </Grid>
```
# Hidden
`Hidden` component will define an element which will be hidden or display at an breakpoint.
* The hidden props is boolean params which is a plus of breakpoint key and "Up" or "Down" key (mdDown, mdUp)
> Up: the element will be display at the start of breapoints
>> mdUp: the md start at 960dp
> Down: the element will be display at the end of breapoints
>> mdDown: the md end at 1279dp (1280 is start of lg)
```
xsUp: boolean enable at 0dp
smUp: boolean enable at 360dp
mdUp: boolean enable at 600dp
lgUp: boolean enable at 960dp
xlUp: boolean enable at 1280dp

xsDown: boolean enable at 359dp
smDown: boolean enable at 599dp
mdDown: boolean enable at 959dp
lgDown: boolean enable at 1919dp
xlDown:...
```