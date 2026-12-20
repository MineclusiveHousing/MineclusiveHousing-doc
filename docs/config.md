# Config

`plugins/HousingPlugin/config.yml`. Run `/housing reload` after editing. Database and Redis changes need a restart.

## Connections

| Key                                                     | Default                     | Meaning                                                            |
| ------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------ |
| `redis.host` · `port` · `password`                      | `localhost` · `6379` · `""` | Redis server                                                       |
| `database.host` · `port` · `name` · `user` · `password` | `localhost` · `3306` · ...  | MySQL                                                              |
| `database.pool-size`                                    | `10`                        | MySQL connections                                                  |
| `database.io-threads`                                   | `4`                         | Background threads for lookups; keep below `pool-size` (minimum 2) |

## World and islands

| Key                                      | Default         | Meaning                                                                                                                                             |
| ---------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `world.name`                             | `HousingWorld`  | The world houses live in                                                                                                                            |
| `island.max-slots`                       | `100`           | Houses that can be open at once                                                                                                                     |
| `island.spawn-y`                         | `65`            | Island height                                                                                                                                       |
| `island.slot-width`                      | `1024`          | Distance between islands (must stay 1024)                                                                                                           |
| `island.warm-pool-min` · `warm-pool-max` | `1` · `20`      | Pre-built islands kept ready                                                                                                                        |
| `island.roam-margin`                     | `24`            | Blocks past the build zone before a player is sent back                                                                                             |
| `island.preload-radius`                  | `4`             | Chunks loaded around spawn before arrival                                                                                                           |
| `island.tick-budget-ms`                  | `25`            | Server time per tick (in ms) for loading and clearing houses. Lower it if the server lags while many houses open or close; raise it to load faster. |
| `themes.default-theme`                   | `""`            | Theme new houses start with                                                                                                                         |
| `house.default-name`                     | `Default House` | Name of a new house                                                                                                                                 |

## Saving and sessions

| Key                               | Default | Meaning                                                 |
| --------------------------------- | ------- | ------------------------------------------------------- |
| `autosave-seconds`                | `120`   | How often open houses save (minimum 15)                 |
| `session.reconnect-grace-minutes` | `15`    | How long a house stays open after its owner disconnects |

## Plots

| Key                    | Default                   | Meaning                        |
| ---------------------- | ------------------------- | ------------------------------ |
| `plot.default-size`    | `32`                      | Starting build area            |
| `plot.hollow-depth`    | `9`                       | How deep a hollow reset digs   |
| `plot.border-material` | `RED_WOOL`                | Block that marks the plot edge |
| `plot.costs.<size>`    | see [Economy](economy.md) | Upgrade prices                 |

## Players and protection

| Key                              | Default | Meaning                                                              |
| -------------------------------- | ------- | -------------------------------------------------------------------- |
| `chat.separate-houses`           | `true`  | Chat stays inside each house                                         |
| `inventory.separate-housing`     | `true`  | Separate inventories for the lobby and each house                    |
| `commands.housing-world.allowed` | list    | Commands allowed inside houses (plus all housing commands)           |
| `join-messages.enabled`          | `true`  | Replace join/leave messages with the `messages.yml` ones, lobby only |
| `join-messages.show-in-housing`  | `false` | Also show them inside houses                                         |

## Atlas

Reports and replays. See [Atlas](features/atlas.md).

| Key                         | Default | Meaning                                                 |
| --------------------------- | ------- | ------------------------------------------------------- |
| `atlas.enabled`             | `true`  | Turn Atlas on or off                                    |
| `atlas.verdicts-needed`     | `5`     | Verdicts a report needs before it is ready for staff    |
| `atlas.accuracy-after`      | `10`    | Decided verdicts before a reviewer sees their accuracy  |
| `atlas.replay.enabled`      | `true`  | Record replays                                          |
| `atlas.replay.seconds`      | `60`    | How much of the past is saved with a report (10 to 300) |
| `atlas.replay.skip-seconds` | `10`    | How far back and forward jump in a replay               |
| `atlas.replay.record-chat`  | `true`  | Include chat in replays                                 |

## Audit log

The list of visits, trust and ban changes and setting changes of each house.

| Key                   | Default | Meaning                                          |
| --------------------- | ------- | ------------------------------------------------ |
| `audit-log.enabled`   | `true`  | Turn the audit log on or off                     |
| `audit-log.keep-days` | `30`    | Older entries are deleted when the server starts |

## Travel menu

| Key                     | Default              | Meaning                                            |
| ----------------------- | -------------------- | -------------------------------------------------- |
| `travel.vip-permission` | `housing.travel.vip` | Permission that puts a house in the VIP channel    |
| `travel.refresh-ticks`  | `40`                 | How often open Travel menus update (20 = 1 second) |

## Pro tools

| Key                             | Default       | Meaning                                   |
| ------------------------------- | ------------- | ----------------------------------------- |
| `pro-tools.max-blocks`          | `250000`      | Most blocks one edit may change           |
| `pro-tools.blocks-per-tick`     | `8192`        | Edit speed (higher is faster but laggier) |
| `pro-tools.selection-particles` | `true`        | Draw the selected region                  |
| `pro-tools.particle-style`      | `shell`       | `shell` or `outline`                      |
| `pro-tools.particle-max`        | `2000`        | Most particles at once                    |
| `pro-tools.particle-ticks`      | `10`          | Redraw speed                              |
| `pro-tools.particle-colour`     | `255, 40, 40` | Particle colour (red, green, blue)        |

## Carpenter

| Key                 | Default               | Meaning                                                       |
| ------------------- | --------------------- | ------------------------------------------------------------- |
| `carpenter.enabled` | `true`                | The helper NPC in every house (see [Carpenter](carpenter.md)) |
| `carpenter.look`    | `false`               | Turn its head to watch nearby players                         |
| `carpenter.name`    | `&8[NPC] &aCarpenter` | Its label                                                     |
| `carpenter.skin`    | `""`                  | Player name whose skin it wears; empty = default skin         |

## Name line

A line of text above each player's name tag.

| Key                                  | Default         | Meaning                                                                                                                                  |
| ------------------------------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `name-line.enabled`                  | `true`          | Turn it on or off                                                                                                                        |
| `name-line.text`                     | `<house_tag>`   | What it says. Use `<player>`, `<house_tag>`, `<house_name>`, `<achievement_points>` or PlaceholderAPI placeholders. Empty shows nothing. |
| `name-line.show-in.lobby` · `houses` | `true` · `true` | Where it is shown                                                                                                                        |
| `name-line.height`                   | `0.8`           | Blocks above the player's head                                                                                                           |
| `name-line.show-to-self`             | `false`         | Let players see their own line                                                                                                           |

## Balloons

A block on a string that floats behind its player (Housing Menu → Decorations).

| Key                                 | Default          | Meaning                                                   |
| ----------------------------------- | ---------------- | --------------------------------------------------------- |
| `balloons.enabled`                  | `true`           | Turn balloons on or off                                   |
| `balloons.show-in.lobby` · `houses` | `false` · `true` | Where they are shown                                      |
| `balloons.height`                   | `3.6`            | Blocks above the player's feet                            |
| `balloons.list`                     | list             | The balloons players can pick: `name`, `block` and `glow` |

## Theme editor

For admins who build [themes](themes.md).

| Key                   | Default  | Meaning                                                                                                                  |
| --------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------ |
| `theme-editor.time`   | `sunset` | Time of day inside a template world. It stands still. Use `dawn`, `day`, `noon`, `sunset`, `night`, `midnight` or ticks. |
| `theme-presets`       | lists    | Biomes, skies and weathers offered when creating themes                                                                  |
| `scoreboard.template` |          | Title and lines of the Theme Editor scoreboard                                                                           |

## Display

| Key                                                      | Meaning                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| `sky-times.day` · `sunset` · `night`                     | World time used for each sky option                                 |
| `action-bar.rotate` · `display-seconds` · `hide-seconds` | Build/Social reminder and rotating tips                             |
| `scoreboard.housing` · `scoreboard.lobby`                | Scoreboard titles and lines (see [Customization](customization.md)) |
| `house-tags.presets`                                     | House tag names and icons                                           |

FurnitureStudio has its own config. The store settings are on the [Furniture store](add-ons/furniture-store.md#settings) page.
