# Overriding the next transition between two Screens

```java
navigator.overrideTransition(new CircularRevealTransition(targetView));
```

# Overriding all transitions

```java
Navigator.withRoot(root)
  .transition(new AwesomeTransition())
  .build();
```

# Implementing your own Transition

```java
public class CrossfadeTransition implements Transition {
  @Override
  public void animate(View from, final View to, NavigationType navType, Direction direction, Callback callback) {
    // animate
    // Call: callback.onAnimationEnd() when the animation is done
  }
}
```