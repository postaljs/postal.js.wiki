## `postal.publish`

***description:*** publishes a message.

***returns:*** the resulting envelope object

### Background
There are two ways to publish messages in postal - using `postal.publish` or calling `publish` on a `ChannelDefinition` instance.  The `postal.publish` method call is provided for convenience so that you don't always need a reference to a `ChannelDefinition` in order to publish.

#### `postal.publish( envelope );`

* `envelope` - an object that contains:
    * `channel` - (optional) channel name (string).  Uses `DEFAULT_CHANNEL` if no channel is provided.
    * `topic` - (required!) the topic string
    * `data` - (optional) value of any type.  This is effectively the message body.
* Example Usage:
```javascript
var env = postal.publish({
    channel: "greeting",
    topic: "say.hello",
    data: {
        firstName: "Bugs",
        lastName: "Bunny"
    }
});
```

#### `postal.publish( topic, data );`

* `topic` - the topic string,
* `data` - the data to be published (i.e.- the message body)
* Uses `DEFAULT_CHANNEL` for the channel name.
* Example Usage:
```javascript
var env = postal.publish( "say.hello", { firstName: "Bugs", lastName: "Bunny" } );
```

#### `postal.publish( channel, topic, data );`

* `channel` - channel name (string).
* `topic` - the topic string,
* `data` - the data to be published (i.e.- the message body)
* Example Usage:
```javascript
var env = postal.publish( "greeting", "say.hello", { firstName: "Bugs", lastName: "Bunny" } );
```