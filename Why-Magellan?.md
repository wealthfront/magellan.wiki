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

 - Reduce interaction with `Activity`s/`Fragment`s by using a Single `Activity` Architecture
 - Create simple, consistent lifecycle for `Screen`s
 - Let `Screen`s survive rotation, but not views
 - Use our own navigation system to avoid annoying serialization
 - Make `Screen`s simple, easy-to-test java objects
 - Separate the logic from the views for simpler testing
