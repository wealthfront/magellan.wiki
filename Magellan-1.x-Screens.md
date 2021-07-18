Screens are the main building blocks in Magellan.

Screens contains your logic. You can think of Screens as Presenters in the [Model View Presenter pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter).

# Implementation

The only method that you are required to implement on a Screen is `createView()`

```java
public class SimpleScreen extends Screen<SimpleView> {
  @Override
  protected SimpleView createView(Context context) {
    return new SimpleView(context);
  }
}
```

# Screen Lifecycle

![screen-lifecycle](https://github.com/wealthfront/magellan/blob/master/assets/screen-lifecyle.png)