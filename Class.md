## Declaration
```javascript
class Drone{

}

let drone = new Drone();
expect(drone instanceof Drone).toBeTruthy();
```
## Constructor
```javascript
class Drone{
  constructor(id, name){
    this.id = id;
    this.name = name;
  }
}

let drone = new Drone('A123', 'Drone');
Console.log(drone.id, drone.name);
Console.log(drone['id'], drone['name']);
```
## Method
## Property
Getter and Setter
## Static method

```javascript
static getCompany(){
    return 'ABC company';
}
```

## Static property
```javascript
export default class Drone{
  constructor(id, name){
    this.id = id;
    this.name = name;
  }
}
// Static property
Drone.maxHeight = 100;
```