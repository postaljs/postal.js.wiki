## `postal.addWireTap`

***description:*** adds a [wiretap](http://www.enterpriseintegrationpatterns.com/WireTap.html) to the message bus. The wiretap is a callback that is invoked when **any** message is published.  It is often useful for logging and/or debugging purposes, but should not be used where a normal `SubscriptionDefinition` would be sufficient.  

***returns:*** an anonymous function that can be used to remove the wiretap (by invoking it).

A wiretap callback can take up to two arguments:

* `data` - the data (message body) of the published message
* `envelope` - the full envelope of the published message, which may include up to:
    * `channel` - the channel name (string)
    * `topic` - the topic (string)
    * `timeStamp` - the date/time the message was published
    * `data` - the value of the published message (message body)

Example Usage:

	var tap = postal.addWireTap( function( d, e ) {
	    console.log( JSON.stringify( e ) );
	});

	// later, to remove the wiretap
	tap();


Be sure to check out the [postal.diagnostics](https://github.com/postaljs/postal.diagnostics) add-on, which takes advantage of wire tap functionality.