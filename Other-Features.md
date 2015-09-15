#### Session Support
If your model object has a property named `session`, it is visible only to the client making the request.  If this object has a method `onclose`, it will be called when the client disconnects.

#### Splice Patch
This module uses the [jsonpatch-observe](https://github.com/ken107/jsonpatch-observe) library, which can generate a non-standard "splice" patch that is potentially more efficient.  If a client can handle the "splice" patch, it may send a SUB command with `{canSplice: true}`.  Array changes for that subscription will then come as splices rather than single-element add/removes.
