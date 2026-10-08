# Introducing custom Recipe slots and more

The introduction of player profiles in version 1.6 has opened up lots of new possibilities for making the game your own. On that basis, I am excited to announce a set of improvements to one of the most popular features of Eggsplode: Recipes!

## Custom Recipe Slots

Previously, the only way to load a custom recipe was to open the JSON editor and either paste code or edit it manually. Doing this before each game was tedious and prone to errors, so now you can access your own custom recipes the same way you access the default ones: through the Recipe menu.

At the bottom of the Recipe menu, you will now find 4 new options starting with "Custom Recipe":

![Screenshot of the new Recipe menu](images/custom_recipes.png)

You can select one of these options, click **Edit**, and enter your own recipe as usual. The next time you select that custom recipe, your custom recipe will be loaded automatically, just like the default ones!

## Other Improvements

In other news, the _Deck size_ option has been fixed and moved from the Balancing settings to a Recipe option. You will find a new setting for it in the [Recipe Maker](https://iqnite.github.io/eggsplode/recipemaker), right below the _Cards per player_ option. Combined with the new custom recipe slots, this makes it more convenient to limit the number of cards in the deck for each game.

## FAQ

### How many custom recipes can I save?

Right now, there are 4 custom recipe slots available. I may add more in the future if there is enough demand for it.

### How can I share my custom recipes with others?

You can share your custom recipes by copying the JSON code from the editor and sending it to your friends. They can then paste it into their own custom recipe slot.

### Can I change the name, description, or emoji of my custom recipes?

Yes, you can change the name, description, and emoji of your custom recipes by editing the JSON code. Note that the name of the recipe does not affect achievement conditions.

### Can others see my custom recipes?

When you start a game, your custom recipe's names and descriptions will be visible in the Recipe menu. Others can see the code of the selected recipe, but they cannot modify it.

### Can I modify the default recipes?

No, like before, the default recipes cannot be overwritten. When you edit a default recipe, it will be stored in a temporary slot and will be lost when the game finishes. If you want to keep your changes, you can copy the code and paste it into one of your custom recipe slots.

### What happens if I leave a game I have created?

If you leave a game (by clicking the **Join** button), are the first player in the list, and have selected a custom recipe, that recipe will be stored in a temporary slot without affecting your saved custom recipes. The Recipe menu will then show the recipes of the new first player.

### I have a custom recipe saved, but I can't see it when I join a game. Why?

If you join a game where you are not the first player, your custom recipes will not be visible in the Recipe menu. Only the first player's recipes are shown to all players. If you want to use your custom recipe, you can create a new game with `/start`.

### Didn't find what you were looking for?

If you have more questions, you can check out the [Recipe guide](https://github.com/iqnite/eggsplode/wiki/Recipes) or ask in the [Eggsplode Discord server](https://discord.gg/jhpjeS372p).
