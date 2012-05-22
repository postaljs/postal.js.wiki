## `postal.channel`

***description:*** returns a `ChannelDefinition` object (or a custom Channel, if a specific type is specified).

#### `postal.channel( topic );`

* `topic` - a string value representing the default topic to be used when subscribing or publishing to the channel.
* Defaults the "channel name" to `DEFAULT_CHANNEL`

#### `postal.channel( definition );`

* `definition` - an object that:
    * must contain a `topic` member (string topic)
    * can optionally contain a `channel` member (string channel name)
    * can optionally contain an `options` member (object - currently the only member supported is `type`)

#### `postal.channel( channel, topic );`

* `channel` - a string value for the channel name
* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel. 

#### `postal.channel( topic, options );`

* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel.
* `options` - an object - currently the only member supported is `type`

#### `postal.channel( channel, topic, options );`

* `channel` - a string value for the channel name
* `topic` - a string value for the default topic to be used when subscribing or publishing to the channel.
* `options` - an object - currently the only member supported is `type`