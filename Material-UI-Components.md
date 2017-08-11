# Install Material-ui:
To install and save in your package.json dependencies, run:
`npm install -S material-ui@next`
To use material-ui icons you need install material-ui-icon package:
`npm install -S material-ui-icons`.
# Material-ui components:
### Button
* Raised
```javascript
    <Button raised color="primary">
      Primary
    </Button>
```
* Flat
```javascript
    <Button flat color="primary" >
      Flat Button
    </Button>
```
* Floating
```javascript
    <Button fab color="accent">
      <Add/>
    </Button>
```
* Icon
```javascript
    <IconButton>
      <AddAlert/>
    </IconButton>
```
* Link
```javascript
    <Button href="https://material-ui-1dab0.firebaseapp.com/component-demos/buttons#flat-buttons">
      Link
    </Button>
```
### TextField:
* Text
```javascript
<TextField id="txtID" margin="normal" />
<TextField id="txtID" label="ID" margin="normal" helperText="The id will be used to login" />
<TextField id="txtID" disabled label="ID" margin="normal"/>
```
* Password
```javascript
<TextField id="txtPass" label="Pass" type="password" margin="normal"/>
```
* Multiline
```javascript
   <TextField id="txtMultiline" label="Multiline" margin="normal" multiline defaultValue={`line1`+`\n`+`line2`}
     InputLabelProps={{
       shrink: true
     }}/>
```
* Date
```javascript
    <TextField id="txtDate" label="Date" margin="normal" type="date" defaultValue="01-01-2017"
      InputLabelProps={{
        shrink: true
      }}/>
```
* Time
```javascript
    <TextField id="txtTime" label="Time" margin="normal" type="time"
     InputLabelProps={{
       shrink: true
     }}/>
```
* Input
```javascript
    <Input
      placeholder="Placeholder"
      className={classes.input}
      inputProps={{
        'aria-label': 'Description',
    }}/>
```
### Table:
* Normal table
```javascript
        <Table>
          <TableHead>
            <TableRow>
              <TableCell>
                Name
              </TableCell>
              <TableCell>
                Age
              </TableCell>
              <TableCell>
                Gender
              </TableCell>
              <TableCell>
                Select
              </TableCell>
            </TableRow>
          </TableHead>
          <TableBody>
            {columnData.map(item =>{
              return(
                <TableRow>
                  <TableCell>
                    {item.name}
                  </TableCell>
                  <TableCell>
                    {item.age}
                  </TableCell>
                  <TableCell>
                    {item.gender}
                  </TableCell>
                  <TableCell>
                    <Checkbox checked={isSelected}/>
                  </TableCell>
                </TableRow>
              );
            })}
          </TableBody>
        </Table>
```
* Select table
> to set an select row used the `selected` prop and an selected item array to store list of selected items in the state object.
```javascript
  onItemSelect(event, id){
    let selected = this.state.selected;
    let selectedIndex = selected.indexOf(id);
    if(selectedIndex == -1){
      selected.push(id);
      this.setState({
        selected: selected
      })
    }else if(selectedIndex >=0){
      selected.splice(selectedIndex, 1);
      this.setState({
        selected: selected
      })
    }
  }
  isSelected(id){
    if (this.state.selected.indexOf(id) >=0){
      return true;
    }
    return false;
  }
...
          <TableBody>
            {columnData.map(item =>{
              const isSelected = this.isSelected(item.id)
              return(
                <TableRow
                  hover
                  onClick={event => this.onItemSelect(event, item.id)}
                  key={item.id}
                  selected={isSelected}>
...
```
* Sort table
```javascript
---
   this.state = {
      IncreaseSort: true
    };
---
sortAge(){
    if(this.state.IncreaseSort){
      this.setState({IncreaseSort: false});
      return this.props.data.sort(function(a, b){
        return (a.age - b.age);
      });
    }else{
      this.setState({IncreaseSort: true});
      return this.props.data.sort(function(a, b){
        return (b.age - a.age);
      });
    }
  }
---
        <Table>
          <TableHead>
            <TableRow>
              <TableCell>
                Name
              </TableCell>
              <TableCell>
                <IconButton onClick={this.sortAge}>
                  {this.state.IncreaseSort == true?<TrendingDown/> : <TrendingUp/>}
                </IconButton>
                Age
              </TableCell>
              <TableCell>
                Gender
              </TableCell>
              <TableCell>
                Select
              </TableCell>
            </TableRow>
          </TableHead>
...
```
### List
* Simple list
```javascript
        <List>
          <ListItem button onClick={this.menuItemClick}>
            <ListItemIcon>
              <Settings/>
            </ListItemIcon>
            <ListItemText primary="Admin" />
          </ListItem>
          <ListItem button onClick={this.menuItemClick}>
            <ListItemIcon>
              <NoteAdd/>
            </ListItemIcon>
            <ListItemText primary="Actions" />
          </ListItem>
       </List>
```
* Divider
> `Divider` will create an line that will devide the list items.
```javascript
        <List>
          <ListItem button onClick={this.menuItemClick}>
            <ListItemIcon>
              <Settings/>
            </ListItemIcon>
            <ListItemText primary="Admin" />
          </ListItem>
          <Divider/>
          <ListItem button onClick={this.menuItemClick}>
            <ListItemIcon>
              <NoteAdd/>
            </ListItemIcon>
            <ListItemText primary="Actions" />
          </ListItem>
       </List>
```
* Icon
```javascript
          <ListItem button onClick={this.menuItemClick}>
            <ListItemIcon>
              <Settings/>
            </ListItemIcon>
            <ListItemText primary="Admin" />
          </ListItem>
```
* Avata
```javascript
          <ListItem button onClick={this.menuItemClick}>
            <Avatar alt="Gal Gadot" src={avata}>
            </Avatar>
            <ListItemText primary="Profile" />
          </ListItem>
```
* Secondary action
> use `ListItemSecondaryAction` to add an second acction in list item.
```javascript
          <ListItem button onClick={this.menuItemClick}>
            <Avatar alt="Gal Gadot" src={avata}>
            </Avatar>
            <ListItemText primary="Profile" />
            <ListItemSecondaryAction>
              <IconButton><CommentIcon/></IconButton>
            </ListItemSecondaryAction>
          </ListItem>
```
### Selection:
* Checkbox
```javascript
      <FormGroup>
        <FormControlLabel control={<Checkbox value="1"/>} label="CheckA"/>
        <FormControlLabel control={<Checkbox value="2"/>} label="CheckB" />
        <FormControlLabel control={<Checkbox value="3"/>} label="Disable" disabled/>
        <FormControlLabel control={<Checkbox value="4" style={{color: "#00FF00"}}/>} label="Green" />
      </FormGroup>
```
* Radio
```javascript
         <FormGroup row>
            <RadioGroup selectedValue={this.state.selected}
                        onChange={(event, value)=>{this.setState({selected: value});}}>
              <FormControlLabel value="Maile" control={<Radio/>} label="Male" />
              <FormControlLabel value="FeMaile" control={<Radio/>} label="FeMale"/>
              <FormControlLabel value="Oher" control={<Radio/>} label="FeMale"/>
              <FormControlLabel value="Disable" control={<Radio/>} label="Disable" disabled  />
            </RadioGroup>
          </FormGroup>
```
* Switcher
```javascript
      <FormGroup >
          <FormControlLabel control={<Switch checked="true"/>} label="A"/>
          <FormControlLabel control={<Switch/>} label="B"/>
          <FormControlLabel control={<Switch />} label="C" disabled/>
      </FormGroup>
```
### Paper
```javascript
      <Paper elevation={1} square>
        <Avatar alt="avata" src={img}></Avatar>
        <Typography type="headline" component="h3">
          Name
        </Typography>
        <Typography type="body1" component="p">
          Gal Gadot
        </Typography>
      </Paper>
```
### Typography
```javascript
        <Typography type="headline" component="h3">
          Name
        </Typography>
        <Typography type="body1" component="p">
          Gal Gadot
        </Typography>
```
### Drawer
> Drawer will define an navigation menu.
```javascript
    <div>
      <IconButton onClick={this.menuCLick}>
        <Menu/>
      </IconButton>
      <Drawer
        anchor={this.props.anchor}
        open={this.state.open}
        onClick={this.menuCLick}
         >
        <MaterialList/>
      </Drawer>
    </div>);
```
### Menu

```javascript
      <div>
        <TextField label="name" value={arr[this.state.selectedIndex]}
                   aria-haspopup="true"
                   aria-controls="tasksMenu"
                   onClick={this.handleOpen}/>
        <Menu
          id="tasksMenu"
          anchorEl={this.state.anchorEl}
          open={this.state.open}
          onRequestClose={this.handleOpen}
        >
          {arr.map((item, index) => (
            <MenuItem key={item}
                      selected={index === this.state.selectedIndex}
                      onClick={event => this.handleMenuItemClick(event, index)}>
              {item}
            </MenuItem>
          ))}
        </Menu>
      </div>
```
### Dialog
```javascript
      <div>
        <Button onClick={this.handleRequestOpen}>Open Dialog</Button>
        <Dialog open={this.state.open} onRequestClose={this.handleRequestClose}>
          <DialogTitle>
            {"Use Google's location service?"}
          </DialogTitle>
          <DialogContent>
            <DialogContentText>
              Let Google help apps determine location. This means sending anonymous location data to
              Google, even when no apps are running.
            </DialogContentText>
          </DialogContent>
          <DialogActions>
            <Button onClick={this.handleRequestClose} color="primary">
              Disagree
            </Button>
            <Button onClick={this.handleRequestClose} color="primary">
              Agree
            </Button>
          </DialogActions>
        </Dialog>
      </div>
```
### Progress
> Material-ui support 2 progress types: CircularProgress and LinearProgress.
```javascript
      <CircularProgress color='accent' />
      <LinearProgress  />
```
* To see more about material-ui components api you can go to [here](https://material-ui-1dab0.firebaseapp.com/component-api/)


