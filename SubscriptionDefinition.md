The `SubscriptionDefinition` constructor function returns an instance of a subscription - providing facilities around the callback subscribed to the specified channel & topic, as well as additional configuration options for the subscription's behavior.  You create new instances of a `SubscriptionDefinition` by either calling the [`postal.subscribe`]() method, or by calling `subscribe` on a [`ChannelDefinition`]() instance.

Be sure to read [What are Subscription?]() for more background information.

### `SubscriptionDefinition` members

Member         | Description
-------------- | ------------- |
`channel`      | The channel name (string)
`topic`        | The topic (string) binding.  It can be a wildcard or plain string topic.
`callback`     | The function to be invoked when the subscription receives a message.  The callback takes two arguments: `callback(data, envelope)`, where `data` is the data publised, and `envelope` is the full message involve which includes (at a minimum) channel, topic, timeStamp and data.
`priority`     | An integer value indicating the subscription callback's priority in relation to other subscribers to the same channel/topic.  The lower the number, the higher the priority.  NOTE: this is a reference value only, do not change it directly.  Instead, use the `withPriority` method call to change it.
`constraints`      | 
`maxCalls`         | 
`context`          | 
`unsubscribe`      |  
`defer`            |  
`disposeAfter`     |  
`ignoreDuplicates` |  
`withConstraint`   |  
`withConstraints`  |  
`withContext`      |  
`withDebounce`     |  
`withDelay`        |  
`withPriority`     |  
`withThrottle`     |  
`subscribe`        | 