#### Session Support
The special property `model.session` lets you (the controller) store an object that is visible only to the client making the request.  If this object has a method `onclose`, it will be called when the client disconnects.

#### Splice Patch
The pushmodel uses the [jsonpatch-observe](https://github.com/ken107/jsonpatch-observe) library, which can generate a non-standard "splice" patch that is potentially more efficient.  If a client can handle the "splice" patch, it may send a SUB command with `{canSplice: true}`.  Array changes for that subscription will then come as splices rather than single-element add/removes.

#### Live Code Update
The pushmodel monitors the controller.js file for changes and automatically reloads it.  This allows code update without requiring restart.  This is useful in live applications since restarting the process causes loss of all client connections.
