As of version 0.9.0, if you are using the full build of postal (not the minimal one), [ConduitJS](https://github.com/ifandelse/ConduitJS) is included as an embedded dependency.

## Integration with SubscriptionDefinitions
The subscribe method on the `SubscriptionDefinition.prototype` is made into a "conduit" - which means it supports a before and after "pipeline". In other words, it's possible to add behavior that will be executed before or after the subscription callback is invoked. As part of this integration, all of the "fluent configuration" options (like `.defer`, `withThrottle`, `withConstraint`, etc.) were refactored to be "before" steps. Any method that is made into a conduit will now have `before` and `after` methods attached to it, however, `before` and `after` methods have also been added to the `SubscriptionDefinition.prototype` in order to support fluent configuration/chaining just like the other prototype methods.

The subscription callback has been made into an *async conduit* - see the ConduitJS documentation for more information.

It's possible for you to add your own steps, which can be done like this:

	// Adding a "before" step in addition to other options
	var sub = channel.subscribe("some.topic", callback)
				.withContext(someInstance)
				.disposeAfter(5)
				.before(function(next, data, envelope){
					if(data.foo === "bar") {
						next(data, envelope);
					}
				});

You can see in the above example that adding a conduit pipeline step that should be executed "before" the subscription callback is invoked consists of calling `before` on the `SubscriptionDefinition` instance and passing in a function that takes three arguments: a `next` continuation callback, and the `data` and `envelope` arguments normally passed to the subscription callback. Since this is an async conduit, you have to explicitly call `next` to proceed to the next step, otherwise it stops executing the pipeline. It's also important to continue passing arguments along the pipeline, or they will be `undefined` in the next step. The syntax is the same for adding "after" steps.

##Integration with ChannelDefinition
The `ChannelDefinition.prototype.publish` method has also been made into a conduit. This might be useful, for example, if you want to include "before" steps that decorate/add metadata to your envelopes:

	channel.publish.before(function(next, envelope){
		var env = envelope;
		// We need to allow for the (topic, data) signature
		if(typeof envelope === "string") {
			env = {
				topic: envelope,
				data: arguments[2]
			};
		}
		env.correlationId = someValue;
		next(env);
	});

> Note: the top-level `postal.publish` call is *also* a conduit. However, be cautious in adding before/after steps here, as it will be applied to *every* publish call, regardless of channel!