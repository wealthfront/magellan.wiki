The foundation [Google](https://www.google.com) wants you to use for making Android apps consists of `Activity`s and `Fragment`s. Unfortunately, there are significant problems with these foundational components. Magellan is our attempt to provide a foundation for building great Android apps, without the problems associated with `Activity`s and `Fragment`s.

# Problems with Activity and Fragments

The best explanation of why Fragments are hard to use is probably [Advocating Against Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97) by [Pierre-Yves Ricau](https://twitter.com/piwai).

Here is a summary of the main issues:

 - Ridiculously [complex lifecycle](https://github.com/xxv/android-lifecycle)
 - Passing objects between `Activity`s/`Fragment`s requires serialization
 - Handling rotation is a pain
 - Poor control of the backstack
 - Hard to test

# Solution

Magellan attempts to avoid the problems with `Activity`s and `Fragment`s by:

 - Reducing interaction with `Activity`s/`Fragment`s by using a Single `Activity` Architecture
 - Creating a simple, consistent lifecycle for `Screen`s
 - Letting `Screen`s survive rotation, but not views
 - Using our own navigation system to avoid annoying serialization
 - Making `Screen`s simple, easy-to-test java objects
 - Separating the logic from the views for simpler testing
