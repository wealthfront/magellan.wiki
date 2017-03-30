In order to navigate from Screen to Screen, you need to use the Navigator.

The Navigator need to be implemented in a way that survives rotation, and is responsible for:
them)
 - Screen navigation
 - Backstack (and you get **full control** of it)
 - Animations between Screens (there is default ones, and you can override

# Creating a Navigator

```java
Navigator.withRoot(new HomeScreen()).build();
```

## Configuring advanced options

```java
Navigator.withRoot(new HomeScreen())
  .transition(transition)
  .maxEventTracked(100)
  .loggingEnabled(BuildConfig.DEBUG)
  .build();
```

# Navigation basics

`goTo(screen)`
`goBack()`

# Advanced navigation

## Build-in complex navigation

`replace(screen)`

`goBackTo(screen)`
`goBackBefore(screen)`

## Rewriting history

```java
navigator.rewriteHistory(new HistoryRewriter() {
 @Override
 public void rewriteHistory(Deque<Screen> history) {
   if (!authenticator.isUserLoggedIn()) {
     history.clear();
     history.push(loginScreen);
   } else {
     history.push(homeScreen);
   }
 }
}
);
```

