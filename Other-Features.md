#### Session Support
If the model object defines the methods "onConnect" and "onDisconnect", they will be called automatically when a client connects and when it disconnects.  The special property `model.session` holds an object that is visible only to the current client.

#### Splice Patch
This module uses the [jsonpatch-observe](https://github.com/ken107/jsonpatch-observe) library, which can generate a non-standard "splice" patch that is potentially more efficient.  If a client can handle the "splice" patch, it may send a SUB command with `{canSplice: true}`.  Array changes for that subscription will then come as splices rather than single-element add/removes.
