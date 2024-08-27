# Overview

Every event listener tracked by an event bus has an invocation priority value. When events are emitted, event listeners are invoked in ascending order of priority value.

> [!IMPORTANT]
> Event buses will not invoke the "next" priority group of callback functions until all callbacks from the previous group have completed.
> This is particularly important when using threaded or asynchronous event buses in which may run multiple callbacks at once.

# Scope

There are three scopes which define priority values: **Event Bus**, **Eventful Class**, and **Event Listener**. These scopes form a hierarchy in which nested scopes implicitly inherit the priority of their parent's scope.

```
EventBus
├── Eventful
│   └── listener
└── listener
```

## Event Bus Scope

Event buses define the broadest priority scope which is implicitly inherited by all bound eventful classes and tracked event listeners.

The default priority of an event bus can be explicitly set during instantiation.

```python
from events.bus import EventBus, AsyncEventBus, ThreadedEventBus

bus = EventBus(default_priority=100)
bus = AsyncEventBus(default_priority=100)
bus = ThreadedEventBus(default_priority=100)

@bus.on("message")
def on_message(*args, **kwargs):
    # inherits priority value of 100
    ...
```

> [!NOTE]
> All event buses have an implicit `DEFAULT_PRIORITY` value of `10000`.

## Eventful Class Scope

The eventful class scope applies to all event listeners defined within the eventful class (or subclasses).

```python
from events import Eventful, AsyncEventful, event_listener


class Messenger(Eventful, priority=50):

    @event_listener("message")
    def on_message(self, *args, **kwargs):
        # inherits priority value of 50
        ...


class AsyncMessenger(AsyncEventful, priority=30):

    @event_listener("message")
    async def on_message(self, *args, **kwargs):
        # inherits priority value of 30
        ...
```

> [!NOTE]
> Eventful priority can be inherited and overridden by subclasses.
>
> ```python
> from events import Eventful
> 
> class BaseMessageService(Eventful, priority=25):
>     ...
> 
> class UserMessageService(BaseMessageService):
>     ...  # priority is inherited as 25
> 
> class SystemMessageService(BaseMessageService, priority=10):
>     ...  # priority is overridden as 10
> ```

> [!WARNING]
> When a subclass overrides a priority value, the priority is overridden for all event listeners of the superclass too.

## Event Listener Scope

Event listeners contain the most specific scope and are not inherited by any other scope.

```python
from events.bus import EventBus
from events import Eventful, event_listener

bus = EventBus(...)


# set priority through decorator
@bus.on("messege", priority=15)
def on_message(*args, **kwargs):
    ...


# set priority through event bus
bus.add_event_listener("messege", on_message, priority=25)


class Messenger(Eventful):

    # set priority through eventful decorator
    @event_listener("message", priority=35)
    def on_message(self, *args, **kwargs):
        ...
```

> [!TIP]
> Event listener priority can be updated by re-adding the event listener to the event bus.
>
> ```python
> from events.bus import EventBus
> 
> bus = EventBus(...)
>
> def on_message(*args, **kwargs):
>     ...
>
> bus.add_event_listener("message", on_message, priority=5)
> bus.add_event_listener("message", on_message, priority=8)
> ```

# Examples

## Invocation Hooks

```python
from enum import IntEnum

from events.bus import EventBus
from events import Eventful, event_listener


class Role(IntEnum):
    BEFORE_HOOK = 1
    DEFAULT     = 2
    AFTER_HOOK  = 3


class ScenarioHooks(Eventful):

    @event_listener("scenario", Role.BEFORE_HOOK)
    def before_scenario(self):
        print("-----------------Start of Scenario-----------------")

    @event_listener("scenario", Role.AFTER_HOOK)
    def after_scenario(self):
        print("------------------End of Scenario------------------")


def on_scenario():
    with open("example.txt") as file:
        print(file.read())


def main():
    # create the event bus with a default priority
    bus = EventBus(default_priority=Role.DEFAULT)

    # bind the event hooks to the event bus
    hooks = ScenarioHooks()
    bus.bind_eventful(hooks)

    # add primary event listeners for the event
    bus.add_event_listener("scenario", on_scenario)

    # dispatch the event
    bus.emit("scenario")


if __name__ == "__main__":
    main()
```
```
-----------------Start of Scenario-----------------
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
------------------End of Scenario------------------
```

> [!TIP]
> Using `IntEnum` to define priority values will help you keep track of which priority to use and can improve code readability!
>
> ```python
> from enum import IntEnum
> from events import Eventful, event_listener
> 
> 
> class Priority(IntEnum):
>     SETUP       = 100
>     BEFORE_HOOK = 200
>     DEFAULT     = 300
>     AFTER_HOOK  = 400
>     TEARDOWN    = 500
>
> 
> class MessageStore(Eventful):
>
>     @event_listener("message", Priority.SETUP)
>     def open_connection(self, message):
>         ...
> 
>     @event_listener("message", Priority.DEFAULT)
>     def save_message(self, message):
>         ...
>
>     @event_listener("message", Priority.TEARDOWN)
>     def close_connection(self, message):
>         ...
> ```
