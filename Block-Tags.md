# Tags

Trees are recognized through tags, so most tree mods work with no code. Add values from a datapack.

## Vanilla tags the mod reads

| Tag | Meaning |
|---|---|
| `#minecraft:logs` | Trunks and branches |
| `#minecraft:leaves` | Canopy. Leaves placed by a player (`persistent=true`) don't count |

A tree needs at least 2 logs and some leaves to be fellable. Trees with no leaves, or logs placed by a player, break normally.

## Sable Trees tags

| Tag | Meaning |
|---|---|
| `sabletrees:tree_foliage` | Canopy that isn't a leaf block: it counts as canopy and falls with the tree |
| `sabletrees:tree_attachments` | Blocks attached to the tree that fall or break with it, like hanging fruit |
| `sabletrees:ignored_logs` | Logs the mod must leave alone |
| `sabletrees:slanted_trunks` | Logs of trunks that climb crooked, in diagonal steps or bending to the side. Normally a log with no straight column down to the ground is a branch. With this tag it counts as trunk: it can be notched, and the tree falls as a whole. Since 0.5.1 |

The mod already fills these tags for the trees it supports out of the box, like the Bountiful Fares fruit and the Ecologics coconut trees and azaleas.

## Log piece tags

Since 0.9.0. Each one exists as a block tag and an item tag, with every wood in it.

| Tag | Pieces |
|---|---|
| `sabletrees:log_walls` | Log walls |
| `sabletrees:log_stairs` | Log stairs, also in `#minecraft:stairs` |
| `sabletrees:log_slabs` | Log slabs, also in `#minecraft:slabs` |
| `sabletrees:log_poles` | Log poles |
| `sabletrees:log_bundles` | Log bundles |

They are not in `#minecraft:logs`, so they never count as part of a tree.

The block tag `sabletrees:natural_ground` is about floors. With a floor on one side of a log wall and one of these blocks under the wall, the floor is drawn up to the logs. It covers dirt, sand, gravel, snow and Nether ground. Add your mod's ground if it isn't in `#minecraft:dirt` or `#minecraft:sand`.

## Item tag: no axe swing

`sabletrees:no_chop_animation` (since 0.8.2) lists items that skip the first-person axe swing. Use it for tools that draw themselves in the player's hand, like the portable saw from Create: Power Grid, which is already in it. In `data/sabletrees/tags/item/no_chop_animation.json`:

```json
{
  "replace": false,
  "values": [
    { "id": "yourmod:chainsaw", "required": false }
  ]
}
```

## Example: a palm tree

Add palm fronds and hanging coconuts of a mod, in `data/sabletrees/tags/block/`:

`tree_foliage.json`

```json
{
  "replace": false,
  "values": [
    { "id": "yourmod:palm_frond", "required": false }
  ]
}
```

`tree_attachments.json`

```json
{
  "replace": false,
  "values": [
    { "id": "yourmod:coconut", "required": false }
  ]
}
```

Use `"required": false`, so the datapack still loads without that mod.
