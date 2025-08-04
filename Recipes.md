> [!CAUTION]
> This article is still under construction and incomplete.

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
- `cards`: An object containing the cards used in the game. More about that in the [cards](cards) section.

# Cards

...
