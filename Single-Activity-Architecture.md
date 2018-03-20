# One Activity to rule them all

Magellan is based on the Single Activity Architecture.

This means you only have one Activity, and Magellan will swap views inside of it for you, with one custom view per Screen:

![single-activity-architecture](https://github.com/wealthfront/magellan/blob/master/assets/single-activity-architecture.gif)

# Rotation

On rotation, the Activity and the Views are destroyed and recreated, but not the Screens.

**Note:**

See also: 