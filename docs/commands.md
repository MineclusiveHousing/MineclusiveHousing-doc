# Commands

## Players

| Command                                                   | Aliases                        | Does                                                                     |
| --------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| `/house`                                                  | `/h`, `/houses`                | Open My Houses                                                           |
| `/house visit <player>`                                   |                                | Visit someone's house (their visiting rule applies)                      |
| `/house trust <player>`                                   |                                | Let a player build in your house                                         |
| `/house ban <player>`                                     |                                | Ban a player from your house                                             |
| `/house kick <player>`                                    |                                | Send a player in your house back to the lobby                            |
| `/house leave`                                            | `/leave`                       | Return to the lobby                                                      |
| `/house settings`                                         |                                | Open the [Housing Menu](features/housing-menu.md)                        |
| `/house name <name>`                                      |                                | Rename your house                                                        |
| `/time <dawn\|day\|noon\|sunset\|night\|midnight\|ticks>` |                                | Time of day on your island                                               |
| `/housetag <tag\|none>`                                   |                                | Set or clear your house tag                                              |
| `/visitingrule <public\|party\|friend\|guild\|private>`   | `/visitrule`, `/visitingrules` | Who may visit                                                            |
| `/toggleborder`                                           | `/border`                      | Show or hide the plot edge                                               |
| `/safemode`                                               |                                | Toggle safe mode in a house                                              |
| `/atlas`                                                  |                                | Open [Atlas](features/atlas.md). Reviewing needs `housing.atlas.review`. |
| `/atlas report`                                           |                                | Report the house you are in, or a player in it                           |

## Pro tools (inside your own plot)

| Command                        | Does                        |
| ------------------------------ | --------------------------- |
| `//set [block]`                | Fill the selected region    |
| `//walls [block]`              | Wall the selected region    |
| `//copy` · `//cut` · `//paste` | Clipboard                   |
| `//undo`                       | Undo the last fill or paste |

Lava, fire, portals, TNT, command blocks and other dangerous blocks can't be used.

## Admins (`housing.admin`)

| Command                                     | Does                                                               |
| ------------------------------------------- | ------------------------------------------------------------------ |
| `/housing world tp <name> [edit\|readonly]` | Open a template world and go there. Read-only if you give no mode. |
| `/housing world import <name>`              | Open a world that is not a theme yet, in edit mode                 |
| `/housing theme ...`                        | Make and manage themes, see below                                  |
| `/housing npc ...`                          | Lobby NPCs, see [NPCs](npcs.md)                                    |
| `/housing debug data\|light`                | Debug information                                                  |
| `/housing reload`                           | Reload config, messages, menus, themes and NPCs                    |

### Themes

The full guide is on the [Themes](themes.md) page.

| Command                               | Does                                                                                                  | Needs edit mode |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------- | --------------- |
| `/housing theme list`                 | List themes, world folders that are not themes yet, and which are open                                | no              |
| `/housing theme create <name>`        | Set up the plot, biome, sky and weather of the template you are in                                    | yes             |
| `/housing theme register <name>`      | Quick setup with an automatic spawn and plot                                                          | yes             |
| `/housing theme set spawn\|carpenter` | Move the theme's spawn or Carpenter spot to where you stand                                           | yes             |
| `/housing theme dummy`                | Show or hide the spawn and Carpenter stand-ins                                                        | no              |
| `/housing theme save`                 | Finish the theme setup you are in. Otherwise, save the template and send everyone in it to the lobby. | yes             |
| `/housing theme unsave`               | Go back to the lobby without saving                                                                   | no              |
| `/housing theme cancel`               | Stop the theme setup you are in                                                                       | no              |
| `/housing theme remove <name>`        | Remove a theme. Its world folder stays.                                                               | no              |
| `/housing theme scan`                 | Look for new themes on disk                                                                           | no              |

### Moved commands

These old commands no longer work. They only tell you the new one.

| Old                                                | New                                       |
| -------------------------------------------------- | ----------------------------------------- |
| `/housing world list` · `save` · `unsave`          | `/housing theme list` · `save` · `unsave` |
| `/housing create theme <name>`                     | `/housing theme create <name>`            |
| `/housing create theme save` · `cancel`            | `/housing theme save` · `cancel`          |
| `/housing create template <name>`                  | `/housing theme register <name>`          |
| `/housing remove theme <name>` · `template <name>` | `/housing theme remove <name>`            |

## Furniture (FurnitureStudio add-on)

| Command           | Does                                                     |
| ----------------- | -------------------------------------------------------- |
| `/fs catalogue`   | Pick furniture to put in your house                      |
| `/fs store`       | Open the [furniture store](add-ons/furniture-store.md)   |
| `/fs store setup` | Make sets, prices and showrooms (`furniturestudio.edit`) |

The builder commands are on the [FurnitureStudio](furniturestudio.md) page. Permissions are on the [Permissions](permissions.md) page.
