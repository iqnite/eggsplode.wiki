`strings.py` contains useful functions that can be used to get and format commonly used strings.

# Messages

To keep the code short and modular, you should not hardcode human-readable text. It is good practice to place it in `resources/messages.json` and reference it with `format_message` in the code instead.

The `format_message` function is very useful to get human-readable text from `messages.json` and format it automatically.

For example, let's say our `messages.json` file looks like this:

```json
{
  "greeting": "Hello, my name is {}.",
  "bye": "Goodbye!"
}
```

And the Python program looks like this:

```python
from eggsplode.strings import format_message
name = "John"
print(format_message("greeting", name))
print(format_message("bye"))
```

The output of the program will look like this:

```markdown
Hello, my name is John.
Goodbye!
```

## Newlines in messages

If your text contains newlines, you can also use a list containing multiple strings instead of a single string. See the example below for better understanding. For example:

JSON:

```json
{
  "story": [
    "Once upon a time, there was a Discord bot called {}.",
    "{} allowed to play card games in chat."
  ]
}
```

Python:

```python
from eggsplode.strings import format_message

print(format_message("story", "Eggsplode"))
```

Output:

```txt
Once upon a time, there was a Discord bot called Eggsplode.
Eggsplode allowed to play card games in chat.
```

> [!CAUTION]
> Be careful when using format arguments on list messages, as the `.format()` function is called on each line. It is recommended to use inline `\n` instead of lists when using format arguments.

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

Know the title of a card and want to get its ID? `get_card_by_title` allows you to do exactly that! Furthermore, the search is case-insensitive, so `Attegg` and `attegg` are the same. If you want to respect case, use `match_case=True`.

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
