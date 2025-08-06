# General

Events are useful to handle major processes that span across multiple objects and functions. Functions can subscribe to events, and when an event is notified, they get all called.

## Subscribing

To subscribe (aka add functions) to an event, use `Event += Function`. To unsubscribe, use `-=` instead. Subscribed functions can be both synchronous or asynchronous.

If the order of function subscription matters (e.g. a function needs to be called before another), use `Event.subscribe(Function, index=...)`, where the `index` is the position where the function will be inserted in the subscription list (`0` = first).

> [!CAUTION]
> You should not rely on the absolute index of a subscribed function, as it might shift if other functions are inserted before it.

## Notifying

To notify (aka call all functions that have subscribed to) an event, use `await Event()`. Optionally, positional and keyword arguments can be passed to the event call.

> [!IMPORTANT]
> Event notifications are always **asynchronous**, which means that they must be called with `await` regardless of the subscribed functions.

# Game Events

Every [game](https://github.com/iqnite/eggsplode/wiki/Game-class-reference) notifies and subscribes to certain events.

## `action_start`

Notified **automatically** when an action (play or draw) is started. `Game.paused` is set to `True` when this is called, pausing the turn timer and preventing any cards (except for special ones, such as Nope) from being played afterwards.

## `action_end`

Notified when an action is considered complete and the turn can continue. Restarts the turn timer, sets `Game.paused` to `False`, and sends a message with the turn prompt.

> [!WARNING]
> Only notify this event if the player is supposed to **continue** their turn afterwards, **not** directly before [`turn_end`](#turn_end). If an action requires additional interaction (such as Altering the Future), make sure this event is notified in all situations (confirmation, timeout, etc.), as **the game will not proceed until either `action_end` or `turn_end` are notified**.
## `turn_start`

Notified **automatically** after the current player is updated. The turn timer is started and the play prompt is shown on notification.

## `turn_end`

Notified when a turn is considered complete and the next turn can start, increasing the current player index if necessary.

This is notified when a normal card is drawn, the turn times out, or a card (such as _Skip_) ends a turn without drawing.

> [!WARNING]
> Actions that require interaction after drawing (such as Defuse) should notify this event **after** the corresponding view is completed (confirmed or timed out).

## `turn_reset`

Notified **automatically** to reset the turn timer. Only used for internal game flow management.

## `game_start` and `game_end`

These events are notified **automatically** once when the game starts and once when it ends.
