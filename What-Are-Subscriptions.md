## What Are Subscriptions?

In it's simplest form, a subscription is nothing more than a callback that gets invoked when a message it is interested in is published.  The postal.js [`SubscriptionDefinition`](https://github.com/ifandelse/postal.js/wiki/SubscriptionDefinition) wraps this simple idea with additional configuration options that allow some complex behaviors to be applied to how and when a subscription callback is invoked.

When a subscription is created, a few things happen (this is assuming the `localBus` implementation is in use):

* The [`SubscriptionDefinition`](https://github.com/ifandelse/postal.js/wiki/SubscriptionDefinition) instance is added to the bus's subscription object (which can be accessed via `postal.configuration.bus.subscriptions`.
    * The channel name is attached to `postal.configuration.bus.subscriptions`, and...
    * the topic binding is attached to the newly added channel name member and is assigned an array, where any subscribers matching the specific channel and topic binding are added.
* An internal message is published on the "postal" channel, with a "subscription.created" topic, indicating that a new subscription has been created for the given channel and topic name.
* The [`SubscriptionDefinition`](https://github.com/ifandelse/postal.js/wiki/SubscriptionDefinition) instance is returned to the caller, so that additional "fluent configuration" options can be applied, if desired, and so that a handle to the subscription can be stored for later `unsubscribe` calls.