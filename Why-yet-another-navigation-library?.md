There is already libraries out there that rest on the exact same ideas as Magellan. Why another one?

The first reason is that when Magellan was started, those library weren't available yet. The second is that Magellan focus first and foremost on **simplicity**.

Magellan only have 2 classes you absolutely need to know about: `Screen` and `Navigator`. In `Screen`s you only need to implement `createView()`, and for `Navigator` you only need to know about `goTo()` and `goBack()`. That's it! No need to worry about state persistency or scopes or whatnot.
