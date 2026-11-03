# Config

File: `config/sabletrees-common.toml`. In game: Mods list, Sable Trees, Config. On a server, the server's file applies.

| Option | Values | Default | What it does |
|---|---|---|---|
| `fallenTrees` | `KEEP`, `BREAK` | `KEEP` | **KEEP:** a settled tree stays as a physics body. **BREAK:** 2 seconds after settling, it breaks into its logs and leaf drops. Trees that had already fallen also break. |
| `sawCut` | `WHOLE`, `SINGLE` | `WHOLE` | What a stationary Create mechanical saw cuts when it touches a fallen tree. **WHOLE:** the whole tree becomes items. **SINGLE:** only the block it touches. |

Everything else is tuned with [Commands](Commands).
