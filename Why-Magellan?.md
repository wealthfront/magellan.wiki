# Problems with Activity and Fragments

The best explanation of why Fragments are hard to use is probably [Advocating Against Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97) by [Pierre-Yves Ricau](https://twitter.com/piwai).

Here is a summary of the main issues:

 - Ridiculously [complex lifecycle](https://github.com/xxv/android-lifecycle)
 - Passing objects requires serialization
 - Destroyed on rotation
 - Poor control of the backstack
 - Hard to test

# Solution

 - Use a Single Activity Architecture
 - Make Screens simple java objects
 - Let Screens survive rotation, but not views
 - Use our own navigation system
 - Separate the logic from the views
