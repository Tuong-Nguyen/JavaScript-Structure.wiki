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
![](https://storage.googleapis.com/material-design/publish/material_v_11/assets/0B8olV15J7abPSGFxemFiQVRtb1k/layout_adaptive_breakpoints_01.png)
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
`Hidden` component will define an component which will be hidden or display at an breakpoint range.
* The hidden props is boolean params which is a plus of breakpoint key and "Up" or "Down" key (mdDown, mdUp)
> Up: the component will be display at the maximum of previous breapoint range and hidden at the breapoint.
```javascipt
// component will be show at 1279dp and hidden at 1280dp.
<Hidden mdUp>
...
</Hidden>
```
> Down: the component will be hidden at the maximum of breapoint range and display at the next breapoint.
```javascipt
// component will be hiden at 1279dp and hidden at 1280dp.
<Hidden mdUp>
...
</Hidden>
```