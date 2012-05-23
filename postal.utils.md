## `postal.utils`

* #### `postal.utils.getSubscribersFor( topic );`

  ***returns:*** an array of `SubscriptionDefinition` objects which are subscribed to the given topic (on the `DEFAULT_CHANNEL`).

  * `topic` - a topic string
  * Uses `DEFAULT_CHANNEL` for the channel name
  * Example Usage:
  ```javascript
  var results = postal.utils.getSubscribersFor( "customer.addItem" );
  // OHSNAP!  Goodbye subscribers...
  _.each( results, function(sub) { sub.unsubscribe(); } );
  ```

* #### `postal.utils.getSubscribersFor( channel, topic );`

  ***returns:*** an array of `SubscriptionDefinition` objects which are subscribed to the given channel & topic.

  * `channel` (string) channel name
  * `topic` - a topic string
  * Example Usage:
  ```javascript
  var results = postal.utils.getSubscribersFor( "orders", "customer.addItem" );
  // OHSNAP!  Making subscribers mad since 2011...
  _.each( results, function(sub) { sub.withDelay(4000); } );
  ```


* #### `postal.utils.getSubscribersFor( channelDefinition );`

  ***returns:*** an array of `SubscriptionDefinition` objects which are subscribed to the given channel & topic.

  * `options` - a `ChannelDefinition` instance OR an object which contains:
    * `channel` - (optional) channel name.  Uses `DEFAULT_CHANNEL` if not provided.
    * `topic` - a topic string
  * Example Usage:
  ```javascript
  // passing a ChannelDefinition
  var channel = postal.channel( "orders", "customer.addItem" );
  var results = postal.utils.getSubscribersFor( channel );
  // OHSNAP!  Making subscribers mad since 2011...
  _.each( results, function(sub) { sub.withDelay(4000); } );

  // passing an object literal
  var results = postal.utils.getSubscribersFor( { channel: "orders", topic: "customer.addItem" } );
  // OHSNAP!  Making subscribers mad since 2011...
  _.each( results, function(sub) { sub.withDelay(4000); } );
  ```

* #### `postal.utils.reset();`
  Removes all subscriptions from the postal instance, effectively "nuking it from orbit".  This method is   primarily used to reset between unit tests, but is available if you need it.