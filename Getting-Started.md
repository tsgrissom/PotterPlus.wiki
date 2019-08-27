## Installation

```
NOTE: Due to configuration changes past Magic version 7.5, BetterPotter configs *are not reverse compatible with older versions*. Make sure you are running a Magic installation of at least 7.5 or wands will not work.
```

* Grab your copy of [Magic](https://www.spigotmc.org/resources/magic.1056/).
* Place the JAR into your `/plugins/` folder and restart your server.
* Verify you have installed the latest version of Magic by performing `/magic` in-game.
* Place the contents of the latest BetterPotter files into your `/plugins/Magic/` folder, replacing any existing contents.
* Restart your server once more.
* Configure to your liking!

## Setup

Certain spells should be attached to [NPCs](https://github.com/elBukkit/MagicPlugin/wiki/NPC)

It's fairly simple to set up NPCs, but there's a few key NPC spells that will help you set up progression for your players. 

### Essential Spells

> TIP: Test spells with /cast <spell-key> in-game.

`ollivander` is the spell for the player to trade the Wand Ticket they receive when they first join the server.

`spellshop` is the spell for the player to spend Academic Credits on new spells and progressing their knowledge.

`upgrades` is the spell for the player to view their progression. The more they cast a spell, the stronger that spell becomes.

### Essential items

> TIP: Items can be given with the /mgive command. 

`ticket` is the wand ticket players will receive when they first join the server.

`randomizedpotterwand` is the wand box that players will receive when they trade their `ticket` at an `ollivander` NPC. This wand box will open and give them their wand when they select it in their inventory.

`ac` is Academic Credits which are the currency the player will obtain through whatever you choose (slaying monsters, attending classes, completing quests, etc.) The player will trade `ac` at a `spellshop` NPC for new spells.