## Textures

| Item | Model | Textures |
|---|---|---|
| Crude Potion | `barebonesbrews:item/rough_potion` | `barebonesbrews:item/potion_overlay`, `barebonesbrews:item/glass_bottle` |
| Crude Splash Potion | `barebonesbrews:item/rough_splash_potion` | `barebonesbrews:item/rough_splash_potion_overlay`, `barebonesbrews:item/rough_splash_potion_bottle` |
| Crude Lingering Potion | `barebonesbrews:item/rough_lingering_potion` | `barebonesbrews:item/rough_lingering_potion_overlay`, `barebonesbrews:item/rough_lingering_potion_bottle` |

`layer0` is the liquid, `layer1` is the bottle. Texture size is 16x16.

To override one, ship a file at the same path:

```
assets/barebonesbrews/textures/item/potion_overlay.png
```

## Names

The keys ending in `.named` are used for items that show a source potion name:

```json
"item.barebonesbrews.rough_potion.named": "Crude %s",
"item.barebonesbrews.rough_splash_potion.named": "Crude Splash %s",
"item.barebonesbrews.rough_lingering_potion.named": "Crude Lingering %s"
```

`%s` is replaced with the source potion name. Keep the space before it in English, and drop it in languages that do not space words.

The keys without `.named` are used when `source_potion` is absent:

```json
"item.barebonesbrews.rough_potion": "Crude Potion"
```

Put a language file at `assets/<namespace>/lang/<locale>.json` with only the keys you change.

Example:

```json
{
  "item.barebonesbrews.rough_potion.named": "Ditchwater %s",
  "item.barebonesbrews.rough_splash_potion.named": "Ditchwater Splash %s",
  "item.barebonesbrews.rough_lingering_potion.named": "Ditchwater Lingering %s",
  "item.barebonesbrews.rough_potion": "Ditchwater Brew"
}
```

## Fluid

```json
"fluid_type.barebonesbrews.rough_potion": "Crude Potion"
```

The fluid has no bucket item. This key is used when another mod displays fluid information.
