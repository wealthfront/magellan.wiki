> Welcome to Magellan! We're working hard on an update; this is the work-in-progress documentation for that update. For the old documentation, see our old wiki page, [[Magellan 1.x Home]]. If you have questions/comments/suggestions for the new documentation, please [submit an issue](https://github.com/wealthfront/magellan/issues/new) and we'll explain ourselves better.

This page describes the class hierarchy of Magellan, including extension points for customization. For help getting started, see [[Thinking in Magellan]] and [our README](https://github.com/wealthfront/magellan/blob/master/README.md). The diagrams have been made with [mermaid.js](https://mermaid-js.github.io/mermaid/#/) (in their [live editor](https://mermaid-js.github.io/mermaid-live-editor)), and are all linked to their editable source.

> [Full diagram in mermaid's live editor, for editing](https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiJSV7aW5pdDoge1widGhlbWVcIjogXCJiYXNlXCIsIFwidGhlbWVWYXJpYWJsZXNcIjogeyBcInByaW1hcnlDb2xvclwiOiBcIiNlNWU1ZTVcIiwgXCJmb250RmFtaWx5XCI6IFwiQmxpbmtNYWNTeXN0ZW1Gb250LHNhbnMtc2VyaWZcIiB9fX0lJVxuY2xhc3NEaWFncmFtXG4gICAgY2xhc3MgRGlzcGxheWFibGUge1xuICAgICAgICA8PGludGVyZmFjZT4-XG4gICAgICAgICt2aWV3OiBWaWV3XG4gICAgICAgICt0cmFuc2l0aW9uU3RhcnRlZCgpXG4gICAgICAgICt0cmFuc2l0aW9uRmluaXNoZWQoKVxuICAgIH1cblxuICAgIGNsYXNzIExpZmVjeWNsZUF3YXJlIHtcbiAgICAgICAgPDxpbnRlcmZhY2U-PlxuICAgICAgICArY3JlYXRlKGNvbnRleHQ6IENvbnRleHQpXG4gICAgICAgICtzaG93KGNvbnRleHQ6IENvbnRleHQpXG4gICAgICAgICtyZXN1bWUoY29udGV4dDogQ29udGV4dClcbiAgICAgICAgK3BhdXNlKGNvbnRleHQ6IENvbnRleHQpXG4gICAgICAgICtoaWRlKGNvbnRleHQ6IENvbnRleHQpXG4gICAgICAgICtkZXN0cm95KGNvbnRleHQ6IENvbnRleHQpXG4gICAgICAgICtiYWNrUHJlc3NlZCgpIEJvb2xlYW5cbiAgICB9XG4gICAgY2xhc3MgTGlmZWN5Y2xlT3duZXIge1xuICAgICAgICA8PGludGVyZmFjZT4-XG4gICAgICAgICtjdXJyZW50U3RhdGU6IExpZmVjeWNsZVN0YXRlXG4gICAgICAgICtjaGlsZHJlbjogTGlzdH5MaWZlY3ljbGVBd2FyZX5cbiAgICAgICAgK2F0dGFjaFRvTGlmZWN5Y2xlKGNoaWxkOiBMaWZlY3ljbGVBd2FyZSlcbiAgICAgICAgK3JlbW92ZUZyb21MaWZlY3ljbGUoY2hpbGQ6IExpZmVjeWNsZUF3YXJlKVxuICAgIH1cbiAgICBjbGFzcyBOYXZpZ2FibGUge1xuICAgICAgICA8PGludGVyZmFjZT4-XG4gICAgfVxuICAgIGNsYXNzIExpZmVjeWNsZUF3YXJlQ29tcG9uZW50IHtcbiAgICAgICAgPDxhYnN0cmFjdD4-XG4gICAgfVxuICAgIGNsYXNzIFN0ZXAge1xuICAgICAgICA8PGFic3RyYWN0Pj5cbiAgICAgICAgK3ZpZXdCaW5kaW5nOiA8Vmlld0JpbmRpbmdUeXBlPlxuICAgIH1cbiAgICBjbGFzcyBKb3VybmV5IHtcbiAgICAgICAgPDxhYnN0cmFjdD4-XG4gICAgICAgICtuYXZpZ2F0b3I6IExpbmVhck5hdmlnYXRvclxuICAgIH1cblxuICAgIERpc3BsYXlhYmxlIDx8LS0gTmF2aWdhYmxlXG4gICAgTGlmZWN5Y2xlQXdhcmUgPHwtLSBOYXZpZ2FibGVcbiAgICBMaWZlY3ljbGVBd2FyZSA8fC0tIExpZmVjeWNsZUF3YXJlQ29tcG9uZW50XG4gICAgTGlmZWN5Y2xlT3duZXIgPHwtLSBMaWZlY3ljbGVBd2FyZUNvbXBvbmVudFxuICAgIExpZmVjeWNsZUF3YXJlQ29tcG9uZW50IDx8LS0gU3RlcFxuICAgIE5hdmlnYWJsZSA8fC0tIFN0ZXBcbiAgICBTdGVwIDx8LS0gSm91cm5leVxuIiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)

# Core library

The `core` library deals with the basics of lifecycle propagation. All provided implementations are built on these interfaces and classes, and any custom implementation should, too. It includes:

```other
classDiagram
    class Displayable {
        <<interface>>
        +view: View
        +transitionStarted()
        +transitionFinished()
    }

    class LifecycleAware {
        <<interface>>
        +create(context: Context)
        +show(context: Context)
        +resume(context: Context)
        +pause(context: Context)
        +hide(context: Context)
        +destroy(context: Context)
        +backPressed() Boolean
    }
    class LifecycleOwner {
        <<interface>>
        +currentState: LifecycleState
        +children: List~LifecycleAware~
        +attachToLifecycle(child: LifecycleAware)
        +removeFromLifecycle(child: LifecycleAware)
    }
    class Navigable {
        <<interface>>
    }
    class LifecycleAwareComponent {
        <<abstract>>
    }

    Displayable <|-- Navigable
    LifecycleAware <|-- Navigable
    LifecycleAware <|-- LifecycleAwareComponent
    LifecycleOwner <|-- LifecycleAwareComponent
```

- `LifecycleAware` **interface**. An object that implements this is able to accept lifecycle events from a parent.
- `LifecycleOwner` **interface**. An object that implements this is able to have child `LifecycleAware` objects, and is responsible for managing these children's lifecycle events.
- `LifecycleAwareComponent` **abstract class**. A default implementation of a `LifecycleAware` object that is also a `LifecycleOwner`.
- `Displayable` **interface**. An object that implements this can be shown on the screen.
- `Navigable` **interface**. An object that implements this can be navigated to, or stored on a backstack. A union of `LifecycleAware` and `Displayable`.
- `LinearNavigator` **class**: a `LifecycleAwareComponent` that manages a backstack of `Navigable`s and handles transitions between them.
- A handful of `LifecycleAwareComponents`, like `Shown`/`CreatedCoroutineScope`, `DialogComponent`, `ViewComponent`, and more.

# ViewBinding implementation

On top of this, we provide an opinionated [ViewBinding](https://developer.android.com/topic/libraries/view-binding)-based implementation, including:

```other
classDiagram
    class Displayable {
        <<interface>>
    }

    class LifecycleAware {
        <<interface>>
    }
    class LifecycleOwner {
        <<interface>>
    }
    class Navigable {
        <<interface>>
    }
    class LifecycleAwareComponent {
        <<abstract>>
    }
    class Step {
        <<abstract>>
        +viewBinding: <ViewBindingType>
    }
    class Journey {
        <<abstract>>
        +navigator: LinearNavigator
    }

    Displayable <|-- Navigable
    LifecycleAware <|-- Navigable
    LifecycleAware <|-- LifecycleAwareComponent
    LifecycleOwner <|-- LifecycleAwareComponent
    LifecycleAwareComponent <|-- Step
    Navigable <|-- Step
    Step <|-- Journey
```

- `Step` **abstract class**: a `LifecycleAwareComponent` that is also `Navigable`. Its associated view is constructed and accessed through view binding and has an associated `CoroutineScope` for management of asynchronous tasks.
- `Journey` **abstract class**: a `Step` that has a `LinearNavigator` to navigate between child steps and keep a backstack.

# Jetpack Compose implentation

And, soon, we'll have a [Jetpack-Compose](https://developer.android.com/jetpack/compose)-based implementation, including:

```other
classDiagram
    class Displayable {
        <<interface>>
    }

    class LifecycleAware {
        <<interface>>
    }
    class LifecycleOwner {
        <<interface>>
    }
    class Navigable {
        <<interface>>
    }
    class LifecycleAwareComponent {
        <<abstract>>
    }
    class ComposeStep {
        <<abstract>>
        +Content: @Composable () -> Unit
    }
    class ComposeJourney {
        <<abstract>>
        +navigator: LinearNavigator
    }

    Displayable <|-- Navigable
    LifecycleAware <|-- Navigable
    LifecycleAware <|-- LifecycleAwareComponent
    LifecycleOwner <|-- LifecycleAwareComponent
    LifecycleAwareComponent <|-- ComposeStep
    Navigable <|-- ComposeStep
    ComposeStep <|-- ComposeJourney
```

- `ComposeStep` **abstract class**: a `Navigable` that is just like the `Step` above, but with compose support instead of ViewBinding support.
- `ComposeJourney` **abstract class**: a `ComposeStep` with a `LinearNavigator` that works with compose.
- A handful of extension functions and wrapper classes that facilitate interoperation between view-based and compose-based `Displayable`s.

# Artifacts

- `magellan-core`
- `magellan-viewbinding`
- `magellan-compose`
- `magellan-compose-interop`
- `magellan-legacy`