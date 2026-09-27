Brew potions in an ordinary cauldron. Mushrooms replace nether wart, and the result is a crude potion: most effects last half as long and lose a level, down to level I.

Minecraft 1.21.1, NeoForge. Install on both client and server.

## Brewing

1. Fill a cauldron with water and put a lit campfire under it.
2. Right-click with a mushroom, then with the potion's brewing ingredients.
3. Wait for the brew, then collect it with glass bottles. A full cauldron gives three bottles.

Add the mushroom and the potion ingredients in any order, one right-click each, up to five items in total. Sneak-right-click before the brew finishes to take the oldest one back.

Add gunpowder to a finished crude potion in a brewing stand to get a crude splash potion, then dragon's breath for a lingering one.

The cauldron needs heat underneath. By default that means a campfire, fire, a magma block, or lava. With Farmer's Delight installed, its heat source tag is included too.

## Mod support

Crude recipes are derived from the brewing table at runtime, so potions added by other mods work as long as they use the standard brewing system.

With Hexalia installed, brewing moves to its small cauldron and the recipes lose the mushroom, since that cauldron only has four slots.

Recipes show up in JEI, REI, and EMI. Jade shows what is in a cauldron.

## Custom content

- [Custom recipes](https://github.com/RainLasea/BareBonesBrews/wiki/Custom-%E2%80%90-recipes): recipe fields, overriding a default recipe, heat source configuration
- [KubeJS](https://github.com/RainLasea/BareBonesBrews/wiki/Custom-%E2%80%90-KubeJS): writing recipes and editing tags from a script
- [Resource packs](https://github.com/RainLasea/BareBonesBrews/wiki/Custom-%E2%80%90-Resource-packs): item textures and names

## Configuration

Settings live in `config/barebonesbrews-common.toml`. Effect duration and strength, excluded potion namespaces, cauldron recipe generation, and the heat source list are all there. Config changes need a restart.

## Reporting problems

Open an issue on the [issue tracker](https://github.com/RainLasea/BareBonesBrews/issues). The log from `logs/latest.log` usually has enough to work with.
