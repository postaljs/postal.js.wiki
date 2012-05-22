The "top level" postal object effectively provides a namespace for postal's facilities.

* The standard browser build (non-AMD) of postal.js attaches this object to the window.
* The AMD build returns the `postal` object from the postal module (and you can do with it what you need from there).
* The node.js build returns the `postal` object as the `module.exports`.

For a breakdown of the members of the `postal` object, please go to the [API Documentation home page](https://github.com/ifandelse/postal.js/wiki/API) and select the item under "The `postal` object" you wish to explore.