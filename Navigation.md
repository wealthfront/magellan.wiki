In order to navigate from `Screen` to `Screen`, you need to use the `Navigator`.

The `Navigator` needs to be implemented in a way that survives rotation, and is responsible for:
 - `Screen` navigation
 - Backstack control (and you get **full control** of it)
 - Animations between `Screen`s (there are defaults, and you can override them if necessary)

# Creating a `Navigator`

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
navigator.navigate(new HistoryRewriter() {
  @Override
  public void rewriteHistory(Deque<Screen> history) {
    // Change history
  }
});
```

## Overriding the default transition

```java
navigator.overrideTransition(new TransitionToUseInsteadOfDefault()).goTo(new Screen());
```

