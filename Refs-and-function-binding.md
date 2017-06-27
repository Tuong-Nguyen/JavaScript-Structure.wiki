## Refs
Refs enables to get the input value from element that declare it.

**Declaration**
Declaring refs as a attribute of a element.

 - In ES6 class

```javascript
<input id="resort"
       type="text"
       ref="resort"/>

<input id="powder"
       type="checkbox"
       ref="powder"  />
```

 - In stateless function

```javascript
let _resort, _powder;
<input id="resort"
       type="text"      
       ref={input => _resort = input}/>

<input id="powder"
       type="checkbox"        
       ref={input => _powder = input}/>
```


**Getting refs value**

As declaration above, the input value would be get by `resort `or `_resort `ref variables as following:
 - In ES6 class

```javascript
inputValue = this.refs.resort.value;
checkboxValue = this.refs.powder.checked;
```

 - In stateless function

```javascript
inputValue = _resort.value;
checkboxValue = _powder.checked;
```

## Function binding

Binding a function to a component as following:

```javascript
export class Test extends Component {

  constructor(props){
    super(props);
    this.submit = this.submit.bind(this);
  }

  submit(e){
    e.preventDefault();
    console.log('Submit');
  }
```
Using `bind()` method to bind itself.

