# Available components

- `ShownScope`: A `CoroutineScope` that is valid between `show()` and `hide()`.
- `CreatedScope`: A `CoroutineScope` that is valid between `create()` and `destroy()`.
- `DialogComponent`: A `LifecycleAware` object for showing and hiding dialogs. It will ensure a dialog is shown while the parent is `Shown` or `Resumed` until the dialog is explicitly hidden.
- `RxDisposer`: An RxJava 2 composite disposable that is disposed in `hide()`.
- `RxUnsubscriber`: An RxJava 1 composite subscription that is unsubscribed in `hide()`.
- `Navigator`: A `View`-based navigator with a simple backstack. Handles transitions and the lifecycle of child `Navigable`s. Useful for most `Journey`s.
  - If you want to use a custom `Navigator` implementation in a Journey of yours, create your own `LifecycleAwareComponent` that navigates how you want and attach it to a `Step` of yours. A more in depth guide will come soon, feel free to [create an issue](https://github.com/wealthfront/magellan/issues/new) to get it prioritized higher.
- `ComposeNavigator` (coming soon): Same as `Navigator` above, but for Jetpack Compose.

# Writing a custom component

Writing a custom component is easy! Just extend either `LifecycleAwareComponent` if you want the ability to have child `LifecycleAware` objects, or simply `LifecycleAware` if that's not necessary. Most of the time, you want to use `LifecycleAwareComponent` so it's easy to add children when necessary.

```kotlin
class MyExampleComponent : LifecycleAwareComponent() {

  val shownScope by lifecycle(ShownScope())

  override fun onShow(context: Context) {
    // Do some set up...
    shownScope.launch { ... }
  }

  override fun onHide(context: Context) {
    // Do some tear down...
  }
}
```

```kotlin
class MyExampleComponent : LifecycleAware {
  override fun show(context: Context) {
    // Do some set up...
  }

  override fun hide(context: Context) {
    // Do some tear down...
  }
}
```

