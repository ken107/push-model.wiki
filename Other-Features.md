#### Session Support
If the model object defines the methods "onConnect" and "onDisconnect", they will be called automatically when a client connects and when it disconnects.  The special property `model.session` holds an object that is visible only to the current client.

#### Private (Hidden) Properties
By default, any property that begins with the underscore character are private and not seen by clients (cannot be subscribed to).  To change this behavior:
```javascript
require("push-model").options.excludeProperty = function(obj, prop) {
  //return true to exclude this property
}
```

#### Splice Patch
This module uses the [jsonpatch-observe](https://github.com/ken107/jsonpatch-observe) library, which can generate a non-standard "splice" patch that is potentially more efficient to apply.  The splice patch is enabled by default, make sure your client can handle this patch, either manually or supported by your jsonpatch lib.  The provided examples use [this](https://github.com/ken107/JSON-Patch).  If you want, you can disable this feature as follows:
```javascript
require("push-model").options.enableSplice = false;
```
