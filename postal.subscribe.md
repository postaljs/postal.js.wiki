## `postal.subscribe`

***description:*** creates a subscription for a given channel/topic.

***returns:*** a `SubscriptionDefinition` object.

#### `postal.subscribe( options );`

* `options` - on object that contains:
    * `channel` - (optional if topic, otherwise required) the channel name (string)
    * `topic` - (optional if channel, otherwise required) the topic name (string)
    * `callback` - (required!) the callback to be fired when the subscription receives a message.  This callback can take up to two arguments (in this order):
        * `data` - just the data published as the message body
        * `envelope` - the full envelope which includes (at a minimum):
            * `channel` - the channel on which the message was published
            * `topic` - the topic used when the message was published
            * `timeStamp` - the date/time the message was published
            * `data` - same as the first argument, the data published with the message

Example Usage:
```javascript
var subscription = postal.subscribe({
    channel: "Customer",
    topic: "order.add.item",
    callback: function(data, envelope) {
        orderProcessor.addItem(data);
    }
});

// to unsubscribe:
subscription.unsubscribe();
```