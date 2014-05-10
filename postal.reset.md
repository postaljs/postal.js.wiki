## postal.reset

Removes all subscriptions from the postal instance, effectively "nuking it from orbit", and also removes any cached topic binding resolutions on the `resolver`. This method is primarily used to reset between unit tests, but is available if you need it.