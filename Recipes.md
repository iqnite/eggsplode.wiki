Recipes allow players to customize which and how many cards are used in a game.

# Structure

Every recipe is a JSON object that **can** have the following values:

```json
{
    "name": "My Recipe",
    "description": "A very cool recipe!",
    "emoji": "😊",
    "cards_per_player": 8,
    "cards": {
        "nope": 5,
        "attegg": 4
    }
}
```

- `name`: The name of the recipe, only used for default recipes.
- `description`: The description of the recipe, only used for default recipes.
- `emoji`: The emoji of the recipe, only used for default recipes.
- `cards_per_player`: The **maximum** amount of cards handed out to each player at the beginning of the game. (default: `8`)
- `cards`: An object containing the cards used in the game. More about that in the [cards](#cards) section.

# Cards

Every item in the `cards` object represents a card and how it should be handled at game start.

> [!TIP]
> The [cards](cards) page contains a list with all the cards you can use and their IDs.

## Card amount

The simplest format contains the card ID and amount:

```json
"reverse": 4
```

In this case, `reverse` is the card ID, and `4` is the amount that should be put in the deck.

> [!NOTE]
> If the amount of **Eggsplode** and **Radioeggtive** cards in the deck is lower than the amount of players minus 1, additional **Eggsplode** cards will be inserted, regardless of amount settings. This is to make sure that every player has a way to die, preventing the deck from running out of cards.

## Advanced properties

If more control is needed, a card can be added as an object instead:

```json
"reverse": {
    "amount": 4,
    "preserve": true,
    "hand_out": 1
}
```

### `amount`

How many of that card should be added to the deck at the beginning, **before** handing out to players.

### `auto_amount`

To be used **instead** of `amount` to define the amount in the deck relative to the amount of players.

For example, if there are 4 players, `"auto_amount": -1` will insert 3 (= 4 - 1) of that card.

> [!IMPORTANT]
> If `auto_amount` is set, the `amount` and `expand_beyond` values will have no effect.

### `hand_out`

How many of that card every player should have at the beginning. Does **not** remove cards from the deck.

For example, if `hand_out` is 2 and `amount` is 4, every player will have 2 of that card, and there will be 4 of that card in the deck.

### `expand_beyond`

Starting at which amount of players the amount of cards should be multiplied.

If set to `null`, the card will not be multiplied.

This cannot be 0. The default value is 5.

For example, if `expand_beyond` is 5 and `amount` is 4, there will be 4 of that card with 2-4 players, 8 with 5-8 players, 12 with 9-12 players, and so on.

### `preserve`

If set to `true`, the card will not be removed to fit the **Maximum cards in deck** [setting](https://github.com/iqnite/eggsplode/wiki/Settings#balancing-settings).
