> [!CAUTION]
> This article is still under construction and incomplete.

The `eggsplode/cards` folder contains modules with the classes and functions that execute the card actions of the base game and expansions. Modules may import from each other, however circular dependencies are not allowed. If a class or function is required by multiple expansions, moving it to a separate module should be considered.

# Linking expansion files

To tell Eggsplode where a certain expansion module is located, an corresponding entry needs to be added to `resources/expansions.json`:

```json
    "radioeggtive": {
        "name": "Radioeggtive",
        "emoji": "☢️"
    }
```

The name and emoji declared in this file are shown in the _Expansions_ menu when starting a game.

In this case, `radioeggtive` is the name of the module that contains the cards (`cards/radioeggtive.py`).

# Linking cards

Every card in an expansion needs to be added to `resources/cards.json` in the following format:

```json
    "reverse": {
        "title": "Reverse",
        "description": "End your turn without drawing and reverse the order of play.",
        "emoji": "🔄️",
        "count": 4,
        "usable": true,
        "explicit": false,
        "expansion": "radioeggtive"
    },
```

- `title`: The name of the card, shown in the play menu, on Nope prompts, and when seeing the future. (required)
- `description`: A brief description of what the card does, shown in the play menu and when hovering over the card. (required)
- `emoji`: An emoji that should represent the card, shown next to the title. (required)
- `count`: The amount of cards that should be placed in the initial deck, before cards are handed to the players. Will be increased when there are more than 5 players. (default: `0`)
- `usable`: Whether the card can be played during normal turns (by using the *Play* button in the menu) (default: `false`)
- `explicit`: If set to `false`, the default Nope prompt is shown when this card is played. Setting this to `true` assumes that either a custom Nope mechanism is being used or the card cannot be noped. (default: `false`)
- `expansion`: The expansion the card belongs to. (default: `base`)

# Defining functions

## Play actions

Play actions are functions that are called when a card is played through the card selection, after the Nope prompt if the card's `explicit` property is set to `false`. They are exposed through a dictionary, like this:

```python
PLAY_ACTIONS = {
    "attegg": attegg,
    "skip": skip,
    "shuffle": shuffle,
}
```

Every function in the play actions must be asynchronous and accept the following arguments:

- `game: Game`: The game this card was called in.
- `interaction: discord.Interaction`: The interaction that was created when the player clicked the _Play_ button or sent `/play`.

For example:

```python
import discord
from eggsplode.core import Game

async def shuffle(
    game: Game, interaction: discord.Interaction
):
    ...
```

You can find more information on writing action functions [here](https://github.com/iqnite/eggsplode/wiki/Actions).

## Draw actions

Draw actions are functions that are called when a card is drawn. They are exposed through a dictionary, like this:

```python
DRAW_ACTIONS = {
    "radioeggtive": radioeggtive,
    "radioeggtive_face_up": radioeggtive_face_up,
}
```

Every function in the draw actions must be asynchronous and accept the following arguments:

- `game: Game`: The game this card was called in.
- `interaction: discord.Interaction`: The interaction that was created when the player clicked the _Draw_ button or sent `/draw`. If there was no interaction (turn timeout), this is the last interaction before this turn.
- `timed_out: bool`: Whether the action was initiated after turn timeout, without player interaction.

For example:

```python
import discord
from eggsplode.core import Game

async def eggsplode(
    game: Game, interaction: discord.Interaction, timed_out: bool = False
):
    ...
```

You can find more information on writing action functions [here](https://github.com/iqnite/eggsplode/wiki/Actions).

## Turn warnings

Turn warnings are functions that are run before every turn and return a text that is displayed below the _Play a card_ and _Draw_ buttons. They are exposed through a list, like this:

```python
TURN_WARNINGS = [
    radioeggtive_warning,
]
```

Every function in the turn warnings must accept a `Game` argument and return a `str`. For example:

```python
from eggsplode.core import Game

def radioeggtive_warning(game: Game) -> str:
    ...
```

## Setup actions

Setup actions are functions that are called once on game start, right after the cards are handed out to the players. They are exposed through a list, like this:

```py
SETUP_ACTIONS = [
    add_eggsplode,
    add_defuse,
]
```

Every function in the setup actions must accept a `Game` argument. For example:

```python
from eggsplode.core import Game

def add_eggsplode(game: Game):
    ...
```

Setup actions are very useful when to make sure that:

- there is a fixed amount of certain cards, and that it is not increased when there are more than 5 players.
- certain cards are not handed out at the beginning.

> [!IMPORTANT]
> Keep in mind the following things when writing setup functions:
>
> - Setup functions from different expansions might not always run in the same order, depending on how the expansions are loaded.
> - The deck is shuffled after setup functions are run.