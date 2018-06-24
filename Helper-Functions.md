#### TrackKeys
When called on an object, this method will create a _keys_ property and keep it populated with the object's keys.
```javascript
function MyModel() {
  this.users = require("push-model").trackKeys({});
  this.signIn = function() {
    this.users[7] = {name: "Ronaldo"};
    this.users[10] = {name: "Messi"};
    console.log(this.users.keys);	//[7,10]
  }
}
```