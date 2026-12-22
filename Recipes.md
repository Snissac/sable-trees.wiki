# Recipes

All crafting recipes are regular vanilla recipe files, so a datapack or KubeJS can change them.

## Log Hook

| Recipe id | Result |
|---|---|
| `sabletrees:hook_head` | Hook Head |
| `sabletrees:hook_handle` | Hook Handle |
| `sabletrees:log_hook` | Log Hook |

## Log pieces

Since 0.9.0. `<wood>` is `oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `crimson` or `warped`. The recipe and its item have the same id.

| Recipe id | Ingredients | Makes | Burn time (ticks) |
|---|---|---|---|
| `sabletrees:<wood>_log_wall` | 6 logs | 12 | 150 |
| `sabletrees:<wood>_log_stairs` | 3 logs | 4 | 225 |
| `sabletrees:<wood>_log_slab` | 3 logs | 6 | 150 |
| `sabletrees:<wood>_log_pole` | 2 logs | 8 | 75 |
| `sabletrees:<wood>_log_bundle` | 4 log poles | 1 | 300 |

One log is worth four thin logs, in the recipes and as fuel. If you change one recipe, check the others, so players can't gain wood by crafting pieces and splitting them. Burn times are in the NeoForge data map `data/neoforge/data_maps/item/furnace_fuels.json`.

## Changing or removing a recipe

To replace one, use the same path in a datapack: `data/sabletrees/recipe/log_hook.json`.

To remove one on NeoForge:

```json
{
  "neoforge:conditions": [ { "type": "neoforge:false" } ]
}
```

With KubeJS:

```js
ServerEvents.recipes(event => {
  event.remove({ id: 'sabletrees:log_hook' })
  event.remove({ id: /^sabletrees:.*_log_bundle$/ }) // every wood
})
```

## Splitting planks

The chopping block has no recipe type of its own. It uses the log's normal 1x1 crafting recipe and gives 50% more. A log with no such recipe stays on the block.

Log pieces split in a fixed way that recipes don't change. See [Building with Logs](Building-with-Logs).

## Cutting board

With Farmer's Delight, the chopping block runs the `farmersdelight:cutting` recipes, so anything that adds those works there too. Items with a food component count toward the 32 cuts that make the block too dirty for food.
