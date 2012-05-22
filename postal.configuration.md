The `postal.configuration` object provides the concrete implementations of the *bindingsResolver* and the actual *bus* implementation (`localBus`, by default), as well as 'constant' values used throughout postal (attached here to allow plugins to take advantage of those values).

###postal.configuration members:

Member         | Description
-------------- | ------------- |
[`bus`]()      | postal provides a default implementation called [`localBus`]().  You can implement your own bus and assign it to this value in place of the default provided by postal.  Behind the scenes, this is the actual "concrete" bus implementation that is used when any of the following methods are accessed: [`postal.publish`](), [`postal.subscribe`](), [`postal.addWireTap`](), [`ChannelDefinition.publish`](), [`ChannelDefinition.subscribe`](), [`SubscriptionDefinition.unsubscribe`]()
[`resolver`]()  | postal provides a default implementation called [`bindingsResolver`]().  The `resolver` is the mechanism by which published message topics are matched to the subscribers which should receive the message.  The `resolver` can be swapped out with a custom implementation (NOTE: postal v0.7.0 is slated to ship with a new `resolver` that matches the [AMQP binding semantics](http://www.rabbitmq.com/resources/specs/amqp0-9-1.pdf) exactly.)
`DEFAULT_CHANNEL` | a "constant" value of "/", which is provided to channel objects where the channel name has not been explicitly provided.
`DEFAULT_PRIORITY` | a "constant" value of 50, which is provided to `SubscriptionDefinitions` unless the `withPriority` configuration method is called on the subscription.
`DEFAULT_DISPOSEAFTER` | a "constant" value of 0, which is provided to `SubscriptionDefinitions` unless the `disposeAfter` configuration method is called on the subscription.
`SYSTEM_CHANNEL` | a "constant" value of "postal", and is used for internal, postal-specific messaging.  For example, subscription.created and subscription.removed messages are published on this channel as `SubscriptionDefinition`s are created and unsubscribed, respectively. 
