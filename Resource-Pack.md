There is a BetterPotter resource pack that is included in the default BetterPotter setup. This resource pack is based on combined aspects of NathanWolf's Magic plugin's survival and potter examples.

Goals for this resource pack
* Avoid bloat. Remove unnecessary aspects of Nathan's resource pack to cut down on file size and get new people right into the game.
* Keep it as modular as possible. The end-user should be able to take the pieces that they want and leave the rest.

Eventual goals of this resource pack include
* More 3D models.
* Custom sounds. These are already partially implemented but the goal is to use them in spells, etc.
* Be the same size if not smaller than the default Magic resource packs.

## This versus Magic resource packs

* Removes chain armor model and textures that were changed by the Potter pack.
* Removes flute and lightsaber noises that are unnecessary and take up space.
* Adds custom sounds for use in spells, etc.

## Custom models

This resource pack adds new models and textures for you to utilize.

### Wands

* Black default wand -> `/minecraft:give @s wooden_hoe{CustomModelData:1}`
* Brown default wand -> `/minecraft:give @s wooden_hoe{CustomModelData:2}`
* White default wand -> `/minecraft:give @s wooden_hoe{CustomModelData:3}`

* Harry Potter's wand -> `/minecraft:give @s wooden_hoe{CustomModelData:10}`
* The Elder Wand -> `/minecraft:give @s wooden_hoe{CustomModelData:11}`
* Narcissa Malfoy's wand -> `/minecraft:give @s wooden_hoe{CustomModelData:12}`

### Brooms

* Firebolt -> `/minecraft:give @s wooden_hoe{CustomModelData:200}`
* Nimbus 2000 -> `/minecraft:give @s wooden_hoe{CustomModelData:201}`
* Nimbus 2001 -> `/minecraft:give @s wooden_hoe{CustomModelData:202}`

### Hats

* Gryffindor scarf -> `/minecraft:give @s iron_ingot{CustomModelData:1}`
* Slytherin scarf -> `/minecraft:give @s iron_ingot{CustomModelData:2}`
* Sorting hat -> `/minecraft:give @s iron_ingot{CustomModelData:3}`

### Misc. Items

* Wand box -> `/minecraft:give @s wooden_hoe{CustomModelData:100}`
* Marauder's Map -> `/minecraft:give @s wooden_hoe{CustomModelData:101}`

## Custom sounds

This resource pack adds custom sounds on top of the ones already introduced by the Magic resource packs. These sounds are:
* `betterpotter.block`
* `betterpotter.cast_blast`
* `betterpotter.cast_break`
* `betterpotter.cast_fire`
* `betterpotter.cast_fire_unique`
* `betterpotter.cast_quiet`
* `betterpotter.cast_sharp`
* `betterpotter.cast_sharp_alt`
* `betterpotter.glass`
* `betterpotter.impact`
* `betterpotter.potion_brew`
* `betterpotter.quick_cast`
* `betterpotter.teleport`
* `betterpotter.whip`
* `betterpotter.whoosh_loud`
* `betterpotter.zap`
* `betterpotter.dark_whoosh`
* `betterpotter.evil_whoosh`
* `betterpotter.ignite`
* `betterpotter.whoosh`
* `betterpotter.swish`

[Magic RP sounds](https://github.com/elBukkit/MagicPlugin/wiki/Sound) (Some have been removed from the BetterPotter pack)

Sound effects included with the BetterPotter resource pack were sourced from [FreeSFX.co.uk](http://www.freesfx.co.uk) and [Zapsplat.com](https://www.zapsplat.com)

## Disabling BetterPotter Resource Pack

If you wish to disable the BetterPotter resource pack in favor of the Potter RP provided by Magic, simply remove the `resource_pack` line from the `config.yml`.

Alternatively, if you don't want the resource pack or use another plugin to manage resource packs, you can disable all Magic-managed RPs by replacing the `resource_pack` line from the `config.yml` with the following:

`resource_pack: ""`