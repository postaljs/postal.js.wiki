The `SubscriptionDefinition` constructor function returns an instance of a subscription - providing facilities around the callback subscribed to the specified channel & topic, as well as additional configuration options for the subscription's behavior.  You create new instances of a `SubscriptionDefinition` by either calling the [`postal.subscribe`]() method, or by calling `subscribe` on a [`ChannelDefinition`]() instance.

Be sure to read [What are Subscriptions?]() for more background information.

### `SubscriptionDefinition` instance members

Member             | Description
------------------ | ------------- |
`channel`          | The channel name (string)
`topic`            | The topic (string) binding.  It can be a wildcard or plain string topic.
`callback`         | The function to be invoked when the subscription receives a message.  The callback takes two arguments: `callback(data, envelope)`, where `data` is the data publised, and `envelope` is the full message involve which includes (at a minimum) channel, topic, timeStamp and data.
`priority`         | An integer value indicating the subscription callback's priority in relation to other subscribers to the same channel/topic.  The lower the number, the higher the priority.  NOTE: this is a reference value only, do not change it directly.  Instead, use the `withPriority` method call to change it.
`constraints`      | an array of predicates added when `withConstraint` or `withConstraints` have been called.
`maxCalls`         | an integer value set when `disposeAfter` has been called on the subscription, indicating how many times the subscription `callback` will fire until the subscription auto-unsubscribes. 
`context`          | an object that will be used as the "this" context inside the `callback` function.

### `SubscriptionDefinition` prototype members

Member             | Description
------------------ | ------------- |
`unsubscribe`      | method that removes the subscription from the message bus so that the `callback` will no longer be invoked. 
`defer`            | configuration method that causes the subscription callback to be fired only when the current stack has cleared.  It's equivalent to `setTimeout( callback, 0 );`. 
`disposeAfter`     | `disposeAfter( num )` - where the num argument is an integer value indicating the number of times you want the subscription `callback` to be invoked before auto-unsubscribing.
`distinctUntilChanged` | configuration method that causes identical messages to be ignored, firing the `callback` only once new data is published.  
`distinctUntilChanged` | configuration method that causes identical **consecutive** messages to be ignored, firing the `callback` only once new data is published. 
`withConstraint`   | `withConstraint( predicate )` where the predicate argument is a function that returns true if the `callback` should fire, or false if it should not.  The predicate takes two args: `predicate( data, envelope );`   
`withConstraints`  | `withConstraints( [ predicate1, predicate2 ] )` - same as `withConstraint`, except it takes an array of predicates, not just one.  
`withContext`      | `withContext( context )` - where the context argument is the object which should be used as the "this" context when the `callback` is invoked. 
`withDebounce`     | `withDebounce( interval )` - where the interval argument is the milliseconds interval to use for debouncing the subscription `callback`.  A debounced subscription will not fire the callback until after the interval has elapsed.  If new messages arrive before the interval has elapsed, it starts over.
`withDelay`        | `withDelay( waitTime )` - where waitTime is the milliseconds interval to delay every `callback` invocation.  This is equivalent to a `setTimeout( callback, interval )`. 
`withPriority`     | `withPriority( priority )` - where the priority argument is an integer specifying the order in which the subscription `callback` should be fired.  Lower number means higher priority.  
`withThrottle`     | `withThrottle( interval )` - where the interval argument is an integer specifying a time interval in milliseconds during which the callback should only be fired **once**.
`subscribe`        | `subscribe( callback )` - sets the `callback` function which gets invoked if the subscription receives a message.  (The `callback` is normally provided as an argument to the `SubscriptionDefinition` constructor function, but this helper method is provided to allow the original `callback` to be changed out.)