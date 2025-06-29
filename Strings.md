> [!CAUTION]
> This article is still under construction and incomplete.

`strings.py` contains useful functions that can be used to get and format commonly used strings.

# Messages

To keep the code short and modular, you should not hardcode human-readable text. It is good practice to place it in `resources/messages.json` and reference it with `format_message` in the code instead.

If your text contains newlines, you can also use a list containing multiple strings instead of a single string. See the example below for better understanding.

> [!CAUTION]
> Be careful when using format arguments on list messages, as the `.format()` function is called on each line. It is recommended to use inline `\n` instead of lists when using format arguments.

The `format_message` function is very useful to get human-readable text from `messages.json` and format it automatically.

For example, let's say our `messages.json` file looks like this:

```json
{
  "greeting": "Hello, my name is {}.",
  "story": [
    "Once upon a time, there was a Discord bot called {}.",
    "{} allowed to play card games in chat."
  ],
  "bye": "Goodbye!"
}
```

And the Python program looks like this:

```python
from eggsplode.strings import format_message
name = "John"
print(format_message("greeting", name))
print(format_message("story", "Eggsplode"))
print(format_message("bye"))
```

The output of the program will look like this:

```markdown
Hello, my name is John.
Once upon a time, there was a Discord bot called Eggsplode.
Eggsplode allowed to play card games in chat.
Goodbye!
```

# Emojis

Discord allows adding custom emojis, however, their IDs differ for each app. To prevent hardcoding, you should add emoji markdown replacements in `resources/emojis.json` instead. For example:

```json
{
  "☢️": "<:radioactive:1356288742226395216>",
  "💣": "<:bomb:1356288709011702083>"
}
```

To replace emojis in a text with their markdown, use the `replace_emojis` function:

```python
from eggsplode.strings import replace_emojis
print(replace_emojis("This is a bomb: 💣"))
```

The above code will produce the following output:

```markdown
This is a bomb: <:bomb:1356288709011702083>
```

Does this look weird? Don't worry, Discord will replace `<:bomb:1356288709011702083>` with your beautiful custom emoji!

> [!TIP]
> Emojis are automatically replaced with their markdown when using `format_message`, making it needless to do an extra call to `replace_emojis`! If you want to prevent an emoji from being replaced, use its markdown alias (e.g. `:bomb:` instead of 💣).

# Card utilities

## Get card ID from title

Know the title of a card and want to get its ID? `get_card_by_title` allows you to do exactly that! Furthermore, the search is case-insensitive, so `Attegg` and `attegg` are the same. If you want to make the respect case, use `match_case=True`.

Here's an example:

```python
from eggsplode.strings import get_card_by_title
print("Card ID: " + get_card_by_title("Alter the Future", match_case=False))
```

Returns:

```markdown
Card ID: alter_future
```

## Insert a tooltip

Want to add those fancy tooltips that show what a card does when you hover over them? The `tooltip` function does that Markdown magic for you! Here's a quick example:

```python
from eggsplode.strings import tooltip
print(tooltip("skip"))
```

Returns:

```markdown
[**Skip**](https://github.com/iqnite/eggsplode/wiki/Cards \"End your turn without drawing.\")
```

Again, this might look like gibberish to you, but when sent on Discord, it will be converted into a handy tooltip!

# Constants

## Absolute constants

- `MAX_COMPONENTS (int)`: The maximum amount of UI components a Discord view can have.

## From `.env`

- `DISCORD_TOKEN (str)`: The bot token used to connect to the Discord API. Do not expose this anywhere!

## From `resources`

- `INFO (dict)`: General constant information about the app, such as the version number.
- `CONFIG (dict)`: Contains local configuration for the app, such as log level.
  - `TEST_GUILD_ID (int)`: Shorthand for `CONFIG.get("test_guild_id")`, the ID of the server in which the management commands should be available.
- `MESSAGES (dict)`: Contains messages displayed to the users through UI components. Used by `format_message`.
- `CARDS (dict)`: Contains [card information](https://github.com/iqnite/eggsplode/wiki/Card-modules).
- `EXPANSIONS (dict)`: Contains name and emoji of each expansion.
- `EMOJIS (dict)`: Contains custom replacements for emojis. Mostly used by `replace_emojis` and `format_message`.
