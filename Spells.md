Main Magic wiki page: [Custom Spells](https://github.com/elBukkit/MagicPlugin/wiki/Custom-Spells)

Spells are a very flexible feature provided by Magic which BetterPotter uses in several ways. Some things to note:

1. All spells in BP inherit from the [Potter example](https://github.com/elBukkit/MagicPlugin/wiki/Potter).
2. That said, most spells in BP have been completely overhauled or heavily tuned to fit the new configuration.
3. All spells are housed in the [spells folder](https://github.com/grisstyl/BetterPotter/tree/master/spells).
4. Modifications to spells made by BP will never be housed in the `spells.yml` file, which is why I recommend you use that file for your changes on top of BetterPotter.

## Ways BetterPotter utilizes spells

* To create graphical menus like progress menus, spell shops, item shops, appearance selectors, etc.
* To power magical items. All magical items are "wands" with spells that enable those items to do cool things.
* For Magic mob abilities. All Magic mobs use spells for their abilities mapped to triggers.
* To power potions. All BetterPotter magic potions, drinkable, throwable or otherwise use spells to handle their effects.
* For actual spells. These are the spells you learn throughout your journey and will cast with your traditional wand.

These are all sorted in folders under the spells folder.