Recipes are generated at runtime from the vanilla brewing table. Install another potion mod, restart, and its potions get crude versions. No config file involved.

Three cases where you write content yourself:

| Goal | Page |
|---|---|
| Change ingredients, brew time, or add a recipe | [Custom recipes](Custom-recipes) |
| Write recipes and tags in a script | [KubeJS](KubeJS) |
| Change textures or item names | [Resource packs](Resource-packs) |

## Recipe IDs

```
barebonesbrews:rough_brewing/<form>/<potion namespace>/<potion path>
```

`form` is `potion`, `splash`, or `lingering`.

```
barebonesbrews:rough_brewing/potion/minecraft/strength
barebonesbrews:rough_brewing/splash/minecraft/strength
barebonesbrews:rough_brewing/lingering/minecraft/strength
barebonesbrews:rough_brewing/potion/minecraft/long_night_vision
```

The drinkable, splash, and lingering recipes of a potion use separate IDs.

Awkward Potion is the exception: its ID is `barebonesbrews:rough_minecraft_awkward_from_cauldron`, with no form segment.

With Hexalia installed the prefix becomes `hexalia_rough/`, and the ingredients do not include a mushroom.

## Item components

```json
"components": {
  "barebonesbrews:source_potion": "minecraft:strength",
  "minecraft:potion_contents": {
    "custom_effects": [{ "id": "minecraft:strength", "amplifier": 0, "duration": 1800 }]
  }
}
```

`barebonesbrews:source_potion` holds the source potion ID, `minecraft:potion_contents` holds the effects. The item name and tooltip read both.

## Exporting the generated recipes

Turn this on in the config:

```toml
dump_generated_recipes = true
```

After a restart the recipes are written to `config/barebonesbrews/generated/`. You can also edit `strength.json` from `examples/datapack` directly.

## Applying changes

Recipes apply on `/reload`. Config options need a restart.
