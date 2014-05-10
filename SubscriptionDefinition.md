The `SubscriptionDefinition` constructor function returns an instance of a subscription - providing facilities around the callback subscribed to the specified channel & topic, as well as additional configuration options for the subscription's behavior.  You create new instances of a `SubscriptionDefinition` by either calling the [`postal.subscribe`](https://github.com/postaljs/postal.js/wiki/postal.subscribe) method, or by calling `subscribe` on a [`ChannelDefinition`](https://github.com/postaljs/postal.js/wiki/ChannelDefinition) instance.

Be sure to read [What are Subscriptions?](https://github.com/postaljs/postal.js/wiki/What-Are-Subscriptions%3F) for more background information.

### `SubscriptionDefinition` instance members

Member             | Description
------------------ | ------------- |
`channel`          | The channel name (string)
`topic`            | The topic (string) binding.  It can be a wildcard or plain string topic.
`callback`         | The function to be invoked when the subscription receives a message.  The callback takes two arguments: `callback(data, envelope)`, where `data` is the data publised, and `envelope` is the full message involve which includes (at a minimum) channel, topic, timeStamp and data.
`context`          | an object that will be used as the "this" context inside the `callback` function. (*Note - this instance prop only exists if the subscription definition isn't taking advantage of [Conduit](https://github.com/ifandelse/ConduitJS) "steps". If you use any configuration methods provided by strategies, then `context` will be located on `callback.context`.*)

### `SubscriptionDefinition` prototype members

These members are the base/core prototype members:

Member             | Description
------------------ | ------------- |
`subscribe`        | `subscribe( callback )` - sets the `callback` function which gets invoked if the subscription receives a message.  (The `callback` is normally provided as an argument to the `SubscriptionDefinition` constructor function, but this helper method is provided to allow the original `callback` to be changed out.)
`unsubscribe`      | method that removes the subscription from the message bus so that the `callback` will no longer be invoked. 
`withContext`      | `withContext( context )` - where the context argument is the object which should be used as the "this" context when the `callback` is invoked. 

If you are using the full build of postal (and not the minimal build), then these "strategy-add-ons" are also available on the prototype:

Member             | Description
------------------ | ------------- |
`after` | allows you to add a custom "post-subscription-invocation" step which fires after every message has been processed. See [Conduit Integration](https://github.com/postaljs/postal.js/wiki/Conduit-Integration) for more info.
`before` | allows  you to add a custom "pre-subscription-invocation" step which fires before every message is processed. See [Conduit Integration](https://github.com/postaljs/postal.js/wiki/Conduit-Integration) for more info.
`defer`            | configuration method that causes the subscription callback to be fired only when the current stack has cleared.  It's equivalent to `setTimeout( callback, 0 );`. 
`disposeAfter`     | `disposeAfter( num )` - where the num argument is an integer value indicating the number of times you want the subscription `callback` to be invoked before auto-unsubscribing.
`distinct` | configuration method that causes identical messages to be ignored, firing the `callback` only once new data is published.  
`distinctUntilChanged` | configuration method that causes identical **consecutive** messages to be ignored, firing the `callback` only once new data is published. 
`once` | configuration method that causes the subscription to unsubscribe after it receives one message. 
`withConstraint`   | `withConstraint( predicate )` where the predicate argument is a function that returns true if the `callback` should fire, or false if it should not.  The predicate takes two args: `predicate( data, envelope );`   
`withConstraints`  | `withConstraints( [ predicate1, predicate2 ] )` - same as `withConstraint`, except it takes an array of predicates, not just one.  
`withDebounce`     | `withDebounce( interval )` - where the interval argument is the milliseconds interval to use for debouncing the subscription `callback`.  A debounced subscription will not fire the callback until after the interval has elapsed.  If new messages arrive before the interval has elapsed, it starts over.
`withDelay`        | `withDelay( waitTime )` - where waitTime is the milliseconds interval to delay every `callback` invocation.  This is equivalent to a `setTimeout( callback, interval )`. 
`withThrottle`     | `withThrottle( interval )` - where the interval argument is an integer specifying a time interval in milliseconds during which the callback should only be fired **once**.