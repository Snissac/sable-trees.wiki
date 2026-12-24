# Config

In game: Mods list, Sable Trees, Config. The file is `config/sabletrees-common.toml`. On a server, the server's file applies to everything except sounds and visuals.

## Gameplay

| Option | Values | Default | What it does |
|---|---|---|---|
| `chopMode` | `HITS`, `VANILLA` | `HITS` | **HITS:** each hit chips the trunk, and better axes need fewer hits. **VANILLA:** normal breaking time. With the Dynamic Trees add-on it's always `VANILLA`. |
| `fallenTrees` | `KEEP`, `BREAK` | `KEEP` | **KEEP:** a fallen tree stays as a physics body. **BREAK:** it breaks into its logs and leaf drops 2 seconds after settling. |
| `lightningFellsTrees` | `true`, `false` | `true` | Lightning fells the tree it strikes. A lightning rod nearby protects it. |

## Create's Options

In game, this screen only shows up with Create installed.

| Option | Values | Default | What it does |
|---|---|---|---|
| `sawStanding` | `FELL`, `CREATE` | `FELL` | Saws on standing trees. **FELL:** the tree falls with physics. **CREATE:** it turns into items, like in Create. |
| `sawLeavesStump` | `true`, `false` | `true` | With `FELL`, the saw leaves a stump. |
| `sawPush` | 0 to 10 | 7 | With `FELL`, how hard the saw pushes the tree. |
| `sawCut` | `SINGLE`, `WHOLE` | `SINGLE` | Saws on fallen trees. **SINGLE:** one block at a time. **WHOLE:** the whole tree at once. |

## Decay Options

| Option | Values | Default | What it does |
|---|---|---|---|
| `stumpRotMinutes` | 30 to 10080 | 105 | Average time for a stump to rot, in minutes. |
| `tallStumpRotMinutes` | 30 to 10080 | 210 | The same, for tall stumps. |
| `rainRotFactor` | 10 to 50 | 25 | How much faster stumps rot in the rain (25 = 2.5x, 10 = no change). |
| `bodyLifetimeMinutes` | 0 to 100000 | 720 | How long fallen trees last, in minutes. 0 = forever. |

## Sounds

| Option | Default | What it does |
|---|---|---|
| `chopSounds` | `true` | Axe hits. |
| `notchSounds` | `true` | The crack of the notch. |
| `fallCreak` | `true` | Creaking as a tree starts to fall. |
| `impactSounds` | `true` | The thud of a landing tree. |
| `effectsVolume` | 10 | Volume, from 0 to 10. |

## Visuals

| Option | Default | What it does |
|---|---|---|
| `particles` | `true` | Wood chips, sawdust and dust. |
| `chopAnimation` | `true` | First-person axe swing. |
| `showArm` | `true` | Shows your arm during the swing. |

Physics values are tuned with [Commands](Commands).

## Wood from other mods

This one has its own file, `config/sabletrees-startup.toml`, and needs a restart.

| Option | Default | What it does |
|---|---|---|
| `moddedWoodPieces` | `true` | Log walls, stairs, slabs, poles and bundles in the wood of other mods. Use the same value on the server and on every client. |

Turning it off removes those blocks from worlds that already have them.
