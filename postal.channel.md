## `postal.channel`

***description:*** creates a `ChannelDefinition` object (or a custom Channel, if a specific type is specified).

***returns:*** a `ChannelDefinition` instance (or a custom version of a `ChannelDefinition`)

#### `postal.channel( topic );`

* `topic` - a string value representing the default topic to be used when subscribing or publishing to the channel.
* Defaults the "channel name" to `DEFAULT_CHANNEL`
* Example Usage:
```javascript
var channel = postal.channel( "my.myopic.topic" );
```

#### `postal.channel( definition );`

* `definition` - an object that:
    * must contain a `topic` member (string topic)
    * can optionally contain a `channel` member (string channel name)
    * can optionally contain an `options` member (object - currently the only member supported is `type`)
* Example Usage:
```javascript
var channel = postal.channel( { channel: "storage", topic: "save.item" } );
```

#### `postal.channel( channel, topic );`

* `channel` - a string value for the channel name
* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel. 
* Example Usage:
```javascript
var channel = postal.channel( "storage", "save.item" );
```

#### `postal.channel( topic, options );`

* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel.
* `options` - an object - currently the only member supported is `type`
* Example Usage:
```javascript
// This assumes a websocket channelType exists!
var channel = postal.channel( "my.myopic.topic", { type: 'websocket' } );
```

#### `postal.channel( channel, topic, options );`

* `channel` - a string value for the channel name
* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel.
* `options` - an object - currently the only member supported is `type`
* Example Usage:
```javascript
// This assumes a websocket channelType exists!
var channel = postal.channel( "storage", "save.item", { type: 'websocket' } );
```