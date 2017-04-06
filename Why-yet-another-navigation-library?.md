There is already libraries out there that rest on the exact same ideas as Magellan. Why another one?

The first reason is that when Magellan was started, those library weren't available yet. The second is that Magellan focus first and foremost on **simplicity**.

Magellan only have 2 classes you absolutely need to know about: `Screen` and `Navigator`.

In `Screen`s you only need to implement `createView()`, and for `Navigator` you only need to know about `goTo()`. Screens only have two events: `onShow()` and `onHide()`.

That's it! No need to worry about state persistency, scopes, controllers, or transactions.

The tradeoff we are making is that to achieve this simplicity, we needed to make though decisions. The two main ones are:
 - Screens are not destroyed on rotation, or even when you navigate to the next screen. Therefore you need to be careful about not storing big objects in them, or leaking the context or the views.
 - We don't restore the state if the process die (you can still manually implement it if you really need to, but you probably don't).

For this last one, we think that the added complexity of dealing with serialization is not worth the small benefit of not losing your state if the process die. It can even be a bad user experience to come back to an app days later and be landed in a random page instead of the home. And more importantly, the default way of implementing an app should definitely not force you to serialize everything.