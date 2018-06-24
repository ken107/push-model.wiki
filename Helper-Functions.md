#### TrackKeys
When called on an object, this method will create a _keys_ property and keep it populated with the object's keys.
```javascript
function MyModel() {
  this.users = require("push-model").trackKeys({});
  this.signIn = function() {
    this.users[1] = {name: "John"};
    console.log(this.users.keys);	//[301]
  }
}
```
