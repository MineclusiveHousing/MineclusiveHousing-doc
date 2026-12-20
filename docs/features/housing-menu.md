# Housing Menu

The **Nether Star** in a house opens the Housing Menu. `/house settings` opens it too. Most things an owner can do start here.

## Finding your way around

Three buttons sit under each other on the left side of the menu:

| Button     | Slot in `menu.yml` | Does                                          |
| ---------- | ------------------ | --------------------------------------------- |
| **Travel** | `27`               | Browse open houses you can join               |
| **Search** | `36`               | Find a button in the Housing Menu by its name |
| **Atlas**  | `45`               | Open [Atlas](atlas.md), the report system     |

The **Furniture** button (the red bed, slot `6`) opens the furniture catalogue. From there players can also open the [Furniture store](../add-ons/furniture-store.md). Without the [FurnitureStudio](../furniturestudio.md) add-on, the button says it is coming soon.

## After an update

Travel and Search moved one row up to make room for Atlas. On the next start the plugin updates your `menu.yml`:

* Buttons still in their old default slot move to the new one. The console lists each change.
* Buttons you moved yourself stay where you put them.
* The Atlas button is added in slot `45`. If you put another button there yourself, change one of the two slots.

Every button can be moved or reworded, see [Customization](../customization.md#menus).
