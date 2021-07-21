> Welcome to Magellan! We're working hard on an update; this is the work-in-progress documentation for that update. For the old documentation, see our old wiki page, [[Magellan 1.x Home]]. If you have questions/comments/suggestions for the new documentation, please [submit an issue](https://github.com/wealthfront/magellan/issues/new) and we'll explain ourselves better.

# Backwards compatibility

We put in a lot of work to make `Screen`s work almost exactly the same as before. The few breaking changes can be found below, but for the most part, most `Screen` logic will work just fine.

## Complete list of breaking changes

Coming soon!

# Interoperation with Magellan 1.x

The hard part about migrating is the awkward time where some of the codebase is using Magellan 2.x but some is still using 1.x.

The two versions have very different navigation models that are inherently incompatible. Magellan 1.x has a more linked-list-like structure, where each screen is responsible for navigating to the next screen; Magellan 2.x has a tree-like, parent-focused structure, where parent `Journey`s are responsible for navigating between their children. If you're unfamiliar with Magellan 2.x's navigation paradigm, see [[Thinking in Magellan]].

In general, the recommended way of making these two paradigms coexist in a single codebase is to use the `Expedition` (i.e. root `Journey`, the one attached to the `Activity`) to navigate between the two.

### Magellan 1.x navigation

[![](https://mermaid.ink/svg/eyJjb2RlIjoiJSV7aW5pdDoge1widGhlbWVcIjogXCJiYXNlXCIsIFwidGhlbWVWYXJpYWJsZXNcIjogeyBcInByaW1hcnlDb2xvclwiOiBcIiNmMGYwZjBcIiwgXCJmb250RmFtaWx5XCI6IFwiQmxpbmtNYWNTeXN0ZW1Gb250LHNhbnMtc2VyaWZcIiB9fX0lJVxuZ3JhcGggTFJcbiAgICBTdGVwT25lKFwiU2NyZWVuT25lXCIpXG4gICAgU3RlcE9uZSAtLT4gU3RlcFR3byhcIlNjcmVlblR3b1wiKVxuICAgIFN0ZXBUd28gLS0-IFN0ZXBUaHJlZShcIlNjcmVlblRocmVlXCIpXG4gICAgIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiJSV7aW5pdDoge1widGhlbWVcIjogXCJiYXNlXCIsIFwidGhlbWVWYXJpYWJsZXNcIjogeyBcInByaW1hcnlDb2xvclwiOiBcIiNmMGYwZjBcIiwgXCJmb250RmFtaWx5XCI6IFwiQmxpbmtNYWNTeXN0ZW1Gb250LHNhbnMtc2VyaWZcIiB9fX0lJVxuZ3JhcGggTFJcbiAgICBTdGVwT25lKFwiU2NyZWVuT25lXCIpXG4gICAgU3RlcE9uZSAtLT4gU3RlcFR3byhcIlNjcmVlblR3b1wiKVxuICAgIFN0ZXBUd28gLS0-IFN0ZXBUaHJlZShcIlNjcmVlblRocmVlXCIpXG4gICAgIiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)

### Magellan 2.x navigation

[![](https://mermaid.ink/svg/eyJjb2RlIjoiJSV7aW5pdDoge1widGhlbWVcIjogXCJiYXNlXCIsIFwidGhlbWVWYXJpYWJsZXNcIjogeyBcInByaW1hcnlDb2xvclwiOiBcIiNmMGYwZjBcIiwgXCJmb250RmFtaWx5XCI6IFwiQmxpbmtNYWNTeXN0ZW1Gb250LHNhbnMtc2VyaWZcIiB9fX0lJVxuZ3JhcGggVERcbiAgICBQYXJlbnQoXCJKb3VybmV5PGJyPih3aXRoIE5hdmlnYXRvcilcIilcblxuICAgIFBhcmVudCAtLT4gU3RlcE9uZShcIlN0ZXBPbmVcIilcbiAgICBQYXJlbnQgLS0-IFN0ZXBUd28oXCJTdGVwVHdvXCIpXG4gICAgUGFyZW50IC0tPiBTdGVwVGhyZWUoXCJTdGVwVGhyZWVcIilcbiAgICAiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9)](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiJSV7aW5pdDoge1widGhlbWVcIjogXCJiYXNlXCIsIFwidGhlbWVWYXJpYWJsZXNcIjogeyBcInByaW1hcnlDb2xvclwiOiBcIiNmMGYwZjBcIiwgXCJmb250RmFtaWx5XCI6IFwiQmxpbmtNYWNTeXN0ZW1Gb250LHNhbnMtc2VyaWZcIiB9fX0lJVxuZ3JhcGggVERcbiAgICBQYXJlbnQoXCJKb3VybmV5PGJyPih3aXRoIE5hdmlnYXRvcilcIilcblxuICAgIFBhcmVudCAtLT4gU3RlcE9uZShcIlN0ZXBPbmVcIilcbiAgICBQYXJlbnQgLS0-IFN0ZXBUd28oXCJTdGVwVHdvXCIpXG4gICAgUGFyZW50IC0tPiBTdGVwVGhyZWUoXCJTdGVwVGhyZWVcIilcbiAgICAiLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ)

## Navigating from 1.x `Screen`s → 2.x `Step`s/`Journey`s

When navigating from 1.x to 2.x, you have a few options. The main goal is to provide the destination’s navigational lamdas in a scalable way, and as such, the solution you choose will depend on the size and complexity of your project.

The most simple version is to put navigation methods directly in the `Expedition`, and inject that into your `Screen`s. At a certain size, however, this gets cumbersome; the next simplest solution is to break it up into smaller, injectable `Router`s that use the `Expedition`’s `Navigator` to navigate between pages.

> **Warning**: It's important not to inject these routers into Magellan 2.x `Journey`s or `Step`s, as this will allow children to navigate away from their parents without the parents' knowledge. While this is not technically wrong, it makes navigation **much** harder to reason about, and should therefore be avoided. This is a similar idea to why all coroutines must live in a `CoroutineScope`.

```kotlin
class MyExpedition : Expedition(...) {
  fun goTo2x() {
    navigator.goTo(Magellan2xJourney())
  }
}

class Magellan1xScreen : Screen<...>(...) {
  @Inject lateinit var expedition: MyExpedition

  fun goTo2x(): {
    expedition.goTo2x()
  }
}
```

## Navigating from 2.x `Step`s/`Journey`s → 1.x `Screen`s

Navigating from 2.x to 1.x is simpler, as there is only one way to do it without breaking encapsulation: pass a navigational lambda down from the `Expedition`.

While it can be painful if you have many layers between the `Expedition` and the Journey requesting this navigation, this is actually the same pattern as you would use for any top-level (`Expedition`-level) navigation. It honors the navigational encapsulation that `Journey`s provide, i.e. that no child can directly perform navigation that affects its parent.

```kotlin
class MyExpedition : Expedition(...) {
  fun goTo1x() {
    navigator.goTo(Magellan1xScreen())
  }

  fun goTo2x() {
    navigator.goTo(Magellan2xJourney { goTo1x() })
  }
}

class Magellan2xJourney(
  val goToMagellan1x: () -> Unit
) : Journey<...>(...) {
  fun onCreate(): {
    navigator.goTo(MyStep(goToMagellan1x))
  }
}

class MyStep(
  val goToMagellan1x: () -> Unit
) : Step<...>(...) {
  fun onSomethingClicked() {
    goToMagellan1x()
  }
}
```