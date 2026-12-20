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
| `/housing world tp <name> [edit\|readonly]` | Load a template world and go there                                 |
| `/housing world list` · `save` · `unsave`   | List templates, save edits, discard edits                          |
| `/housing create template <name>`           | Register the world you stand in as a template                      |
| `/housing create theme <name>`              | Register a template as a theme                                     |
| `/housing theme list` · `scan`              | List or rescan themes                                              |
| `/housing theme dummy`                      | Show or hide the spawn and Carpenter stand-ins in a template world |
| `/housing theme set spawn\|carpenter`       | Move the theme's spawn or Carpenter spot to where you stand        |
| `/housing remove template\|theme <name>`    | Remove one                                                         |
| `/housing debug data\|light`                | Debug information                                                  |
| `/housing reload`                           | Reload config, messages, menus, themes and NPCs                    |
| `/housing npc ...`                          | Lobby NPCs, see [NPCs](npcs.md)                                    |

## Furniture (FurnitureStudio add-on)

| Command           | Does                                                     |
| ----------------- | -------------------------------------------------------- |
| `/fs catalogue`   | Pick furniture to put in your house                      |
| `/fs store`       | Open the [furniture store](add-ons/furniture-store.md)   |
| `/fs store setup` | Make sets, prices and showrooms (`furniturestudio.edit`) |

The builder commands are on the [FurnitureStudio](furniturestudio.md) page. Permissions are on the [Permissions](permissions.md) page.
