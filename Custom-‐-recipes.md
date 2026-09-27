The recipe type is `barebonesbrews:rough_brewing`. Recipes go in `data/<namespace>/recipe/<path>.json`.

## Fields

```json
{
  "type": "barebonesbrews:rough_brewing",
  "ingredients": [
    { "tag": "c:mushrooms" },
    { "item": "minecraft:blaze_powder" }
  ],
  "result": {
    "id": "barebonesbrews:rough_potion",
    "count": 1,
    "components": {
      "barebonesbrews:source_potion": "minecraft:strength",
      "minecraft:potion_contents": {
        "custom_effects": [{ "id": "minecraft:strength", "amplifier": 0, "duration": 1800 }]
      }
    }
  },
  "duration": 300
}
```

| Field | Required | Notes |
|---|---|---|
| `ingredients` | yes | 1 to 5 ingredients, order does not matter |
| `result` | yes | An item stack, components allowed |
| `duration` | no | Brew time in ticks, default 400. 20 ticks = 1 second |
| `experience` | no | Experience granted on completion, default 0 |

## Ingredients

```json
{ "item": "minecraft:sugar" }
{ "tag": "c:mushrooms" }
```

`c:mushrooms` is a common tag, so it picks up mushrooms added by other mods.

## Result components

`barebonesbrews:source_potion` holds the source potion ID. Without it the item name falls back to the generic "Crude Potion".

Each entry in `minecraft:potion_contents` accepts:

| Field | Default |
|---|---|
| `id` | required |
| `amplifier` | 0 |
| `duration` | 0 |
| `ambient` | false |
| `show_particles` | true |
| `show_icon` | same as `show_particles` |

The colour is computed from `custom_effects`. `custom_color` is not needed.

## Overriding a default recipe

The file name matches the recipe ID. To override the Strength recipe:

`data/my_pack/recipe/rough_brewing/potion/minecraft/strength.json`

```json
{
  "type": "barebonesbrews:rough_brewing",
  "ingredients": [
    { "tag": "c:mushrooms" },
    { "item": "minecraft:amethyst_shard" }
  ],
  "result": {
    "id": "barebonesbrews:rough_potion",
    "count": 1,
    "components": {
      "barebonesbrews:source_potion": "minecraft:strength",
      "minecraft:potion_contents": {
        "custom_effects": [{ "id": "minecraft:strength", "amplifier": 0, "duration": 1800 }]
      }
    }
  },
  "duration": 200
}
```

The drinkable, splash, and lingering recipes are three separate files, so override them one at a time.

## Adding a recipe

`data/my_pack/recipe/hearty_brew.json`

```json
{
  "type": "barebonesbrews:rough_brewing",
  "ingredients": [
    { "tag": "c:mushrooms" },
    { "item": "minecraft:golden_apple" },
    { "item": "minecraft:glistering_melon_slice" }
  ],
  "result": {
    "id": "minecraft:potion",
    "count": 1,
    "components": {
      "minecraft:potion_contents": {
        "custom_effects": [
          { "id": "minecraft:regeneration", "amplifier": 1, "duration": 900 },
          { "id": "minecraft:absorption", "amplifier": 0, "duration": 2400 }
        ]
      }
    }
  },
  "duration": 600
}
```

A vanilla potion bottle as the result does not need `source_potion`.

## Ingredient matching

An ingredient set matches one recipe. Recipes that share a set never fire.

The generator skips potions with duplicate ingredients, such as the three that use a fermented spider eye (Slowness, Harming, Invisibility). Those potions ship without a default recipe.

## Heat sources

Default:

```toml
cauldron_heat_sources = ["#barebonesbrews:heat_sources"]
```

Three selector forms, mixable:

```toml
cauldron_heat_sources = [
  "minecraft:magma_block",
  "#minecraft:campfires",
  "minecraft:furnace[lit=true]",
]
```

A block with a `lit` property has to be lit. `[lit=false]` inverts that.

A selector with a wrong block ID, property name, or property value matches nothing and reports no error.

Changing this option stops `barebonesbrews:heat_sources` from being read.

The option does not affect Hexalia.

Tag form:

`data/my_pack/tags/block/heat_sources.json`

```json
{
  "replace": false,
  "values": ["minecraft:diamond_block", "#minecraft:campfires"]
}
```

Tags are read during matching, so `/reload` applies them.
