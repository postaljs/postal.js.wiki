The `postal.channelTypes` object provides a namespace for the [`ChannelDefinition`]() constructor functions.

### Quick Background
By default, postal provides a **local** channel - which acts as a reference to the built-in `ChannelDefinition` constructor function (which creates a local, in-memory channel).  However, it's possible for custom channel types to be created.  For example, the experimental [postal.socket](https://github.com/ifandelse/postal.socket) plugin implements a `websocket` channel type.  When the plugin is included, it creates a `websocket` member on the `postal.channelTypes` object, assigning the `SocketChannel` constructor function as the value.

### How it's Used
When the `postal.channel` method is called, it defaults to the **local** channelType, unless the user specifically overrides the channel type by providing the `options` argument to the `postal.channel` call.  For example:

```javascript
// of course, this assumes that a "websocket" channel type exists under postal.channelTypes
var channel = postal.channel( "ChannelName", "Some.Topic", { type : "websocket" } );
```

This approach allows for n-number of channel types to be created, as long as they each have a unique name under `postal.channelTypes` - all while allowing a single point of entry in creating a channel with the `postal.channel` call.