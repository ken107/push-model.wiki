These functions can be called from anywhere within your controller.js.

#### DefPrivate
Define a private (non-enumerable) property.  Private properties are not observed and not visible to clients.
```javascript
defPrivate(obj, propName, value)
```

#### TrackKeys
When called on an object, this method will create a _keys_ property and keep it populated with the object's keys.
```javascript
var users = {};
trackKeys(users);
users[301] = {name: "John"};
console.log(users.keys);		//[301]
```
