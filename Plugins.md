List of known postal.js plugins/add-ons.

* [postal.diagnostics](https://github.com/postaljs/postal.diagnostics) - provides "smart" wiretaps for you to log all (or a subset of) messages being published to the console, local storage, a file, etc.
* [postal.when](https://github.com/postaljs/postal.when) - enables message-bus-based 'deferred' style behavior
* [postal.federation](https://github.com/postaljs/postal.federation) - provides the common functionality necessary to enable a postal instance to be 'federated' with other instances of postal across various transports, but does not provide any transport adapters itself.
* [postal.xframe](https://github.com/postaljs/postal.xframe) - postal.federation plugin/transport adapter to federate instances of postal across iframe/window boundaries.
* postal.transcriber - a wiretap plugin that captures messages (stores them or transmits them to a remote endpoint) for later use and/or analysis. (this one isn't live yet)
* postal.replay - a custom bus implementation that replays a given set of messages (for example - a batch of message captured by postal.transcriber). (this one isn't live yet)