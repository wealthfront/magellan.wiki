# Overriding the next transition between two Screens

```java
navigator.overrideTransition(new CircularRevealTransition(targetView));
```

# Available transitions

 - DefaultTransition

![normal_transition_and_back](https://github.com/wealthfront/magellan/blob/master/assets/normal_transition_and_back.gif)

 - CircularRevealTransition

![circular_reveal_transition](https://github.com/wealthfront/magellan/blob/master/assets/circular_reveal_transition.gif)

 - CrossfadeTransition
 - NoAnimationTransition

# Overriding all transitions

```java
Navigator.withRoot(root)
  .transition(new AwesomeTransition())
  .build();
```

# Implementing your own Transition

```java
public class AwesomeTransition implements Transition {
  @Override
  public void animate(View from, final View to, NavigationType navType, Direction direction, Callback callback) {
    // animate
    // Call: callback.onAnimationEnd() when the animation is done
  }
}
```