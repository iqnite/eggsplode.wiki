Recipes allow players to customize which and how many cards are used in a game.

> [!TIP]
> The easiest way to create custom recipes is through the [Recipe Maker](https://iqnite.github.io/eggsplode/recipemaker), which does not require editing JSON code.

# Structure

Every recipe is a JSON object that **can** have the following values:

```json
{
    "name": "My Recipe",
    "description": "A very cool recipe!",
    "emoji": "😎",
    "cards_per_player": 8,
    "deck_size": 50,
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
- `deck_size`: The **maximum** amount of non-Eggsplode cards that can be on the deck after handing out and shuffling. Excessive cards will be removed from the deck to account for this setting.
- `cards`: An object containing the cards used in the game. More about that in the [cards](#cards) section.

# Cards

Every item in the `cards` object represents a card and how it should be handled at game start. For example:

```json
"reverse": {
    "amount": 4,
    "preserve": true,
    "hand_out": 1
}
```

> [!TIP]
> The [cards](cards) page contains a list with all the cards you can use and their IDs.

## `amount`

How many of that card should be added to the deck at the beginning, **before** handing out to players. In the example below, there will be 4 Attegg cards in the deck, and some may be handed out to players:

```json
"attegg": {
  "amount": 4
}
```

If only the amount is needed, the following short format can be used instead:

```json
"attegg": 4
```

> [!NOTE]
> If the total amount of **Eggsplode** and **Radioeggtive** cards in the deck is lower than the amount of players minus 1, additional **Eggsplode** cards will be inserted to reach that amount, regardless of the settings. This is to make sure that every player has a way to die, preventing the deck from running out of cards.

## `auto_amount`

To be used **instead** of `amount` to define the amount in the deck relative to the amount of players.

For example, if there are 4 players, `"auto_amount": -1` will insert 3 (= 4 + (-1)) of that card.

> [!NOTE]
> If `auto_amount` is set, the `amount` and `expand_beyond` values will have no effect.

## `hand_out`

How many of that card every player should have at the beginning. Does **not** remove cards from the deck.

For example, if `hand_out` is 2 and `amount` is 4, every player will have 2 of that card, and there will be 4 of that card in the deck.

## `expand_beyond`

Starting at which amount of players the amount of cards should be multiplied.

If set to 0 or `null`, the card will not be multiplied. The default value is 5.

For example, if `expand_beyond` is 5 and `amount` is 4, there will be 4 of that card with 2-4 players, 8 with 5-8 players, 12 with 9-12 players, and so on.

## `preserve`

If set to `true`, the card will not be removed to fit the **Maximum cards in deck** [setting](https://github.com/iqnite/eggsplode/wiki/Settings#balancing-settings).
