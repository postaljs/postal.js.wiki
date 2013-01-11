The "top level" postal object effectively provides a namespace for postal's facilities.

* The standard client (non-AMD) scenarios, the `postal` object is attached to the window.
* In client-side AMD scenarios, the postal module returns the `postal` object (and you can do with it what you need from there).
* In common-js (e.g. - node.js) the module returns a factory method to which you must pass postal's dependencies (currently only underscore.js/lodash). Once you invoke that factory method, passing in underscore/lodash, it returns the `postal` object.

For a breakdown of the members of the `postal` object, please go to the [API Documentation home page](https://github.com/postaljs/postal.js/wiki/API) and select the item under "The `postal` object" you wish to explore.