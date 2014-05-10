Top-level method that takes a `SubscriptionDefinition` as an argument and unsubscribes it so that it no longer receives any messages, etc. This is an alternative to calling `unsubscribe` on a `SubscriptionDefinition` instance.

Example:

	var sub = postal.subscribe({
		channel: "ui",
		topic: "some.#.topic",
		callback: function(d, e) {
			// do something with data
		}	
	});

	postal.unsubscribe(sub);

	// it's also possible to do this:
	// (i.e. - not pass a SubscriptionDefinition)
	postal.unsubscribe({
		channel: "ui",
		topic: "some.#.topic"
	});