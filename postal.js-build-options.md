There are two builds created for postal:

* Full build - located under `lib/postal.js` (or `lib/postal.min.js`)
* Minimal build - located under `lib/basic/postal.basic.js` (or `lib/basic/postal.basic.min.js`)

The Full build has everything, of course. :-)

The Minimal/Basic build does not have the [ConduitJS]() integration (so no pipeline steps are possible for `SubscriptionDefinition` callbacks, nor `ChannelDefinition.prototype.publish`. The minimal build's `SubscriptionDefinition.prototype` only contains `subscribe`, `unsubscribe` and `withContext`.

The minimal build is there if you don't need the extra features and are under strict file size constraints.

