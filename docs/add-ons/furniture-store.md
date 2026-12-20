# Furniture store

Sell furniture in sets. A player who buys a set can place its pieces in their houses. The store is part of [FurnitureStudio](../furniturestudio.md).

Furniture that is in no set stays **free for everyone**. You choose what to sell by putting it in a set.

{% hint style="warning" %}
Paid sets need **Vault** and an economy plugin. Without them, players can't buy paid sets. Free sets work without Vault.
{% endhint %}

## Set up the store

You need `furniturestudio.edit` and some furniture made with `/fs create`.

{% stepper %}
{% step %}
## Make a set

Run `/fs store setup`, click **New Furniture Set** and type its name.
{% endstep %}

{% step %}
## Choose the pieces

Click **Pieces**, then left-click furniture to add it or take it out. Right-click a piece to rename it. Press **Q** on a piece to use the item in your hand as its icon.
{% endstep %}

{% step %}
## Set the price

Click **Price** and type a whole number. Type `0` to make the set free. With **Sale**, left-click adds 5% off and right-click takes 5% away, up to 95%.

To change the set's icon, click an item in your own inventory.
{% endstep %}

{% step %}
## Put it on display

Click **Put on Display** and pick a piece. Now you carry it: scroll to turn, sneak and scroll to resize, right-click to put it down, left-click to stop.
{% endstep %}

{% step %}
## Start selling

Click **Not for Sale** to switch it to **For Sale**. A set needs at least one piece first.
{% endstep %}
{% endstepper %}

Use **See the Seller Menu** to check what players will see.

### Other buttons

| Button            | Does                                                                                                     |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Clear Display** | Shift-click to take away every displayed piece of the set                                                |
| **Delete Set**    | Shift-click to delete the set and its display. Its pieces become free again unless another set has them. |

## The showroom

Displayed pieces can stand in any world, but not in a house or in the furniture workshop.

* Players who **right-click** a piece see the seller menu for its set.
* The set's name appears on screen when they walk up to it, if the set is for sale.
* With `furniturestudio.edit`, **sneak and right-click** a piece to take it away.

## Buying

Players can open the store in three ways:

* Right-click a piece in the showroom.
* Run `/fs store`.
* Click **Furniture** in the Housing Menu, then **Furniture Store**.

They click a set, check the price and click **Confirm**. The pieces can then be placed from the furniture catalogue. In the catalogue, furniture they don't own yet has a red name and opens the set when clicked.

If a purchase can't be saved, the player gets their money back.

## Seller NPC

Make an NPC that opens the store (see [NPCs](../npcs.md)):

```
/housing npc create seller
/housing npc lines seller &aFurniture Store | &e&lRIGHT CLICK
/housing npc action seller add command fs store
```

To open one set instead, add its id: `/housing npc action seller add command fs store <set id>`. You can see the id on the set's icon in `/fs store setup`.

## Commands

| Command              | Who                    | Does                                  |
| -------------------- | ---------------------- | ------------------------------------- |
| `/fs store`          | everyone               | Open the store. `/fs shop` works too. |
| `/fs store <set id>` | everyone               | Open one set                          |
| `/fs store setup`    | `furniturestudio.edit` | Make sets, prices and displays        |

## Permissions

| Permission              | Default  | Allows                                        |
| ----------------------- | -------- | --------------------------------------------- |
| `furniturestudio.place` | everyone | Buy furniture and place it in your own house  |
| `furniturestudio.edit`  | op       | Build models and set up the store             |
| `furniturestudio.free`  | op       | Place furniture from sets without buying them |

{% hint style="info" %}
Test buying as a **non-op player**. Ops have `furniturestudio.free`, so nothing is locked for them.
{% endhint %}

## Settings

In `plugins/FurnitureStudio/config.yml`:

```yaml
store:
  show-title: true
  title-distance: 6
  icons:
    all-sets: CHEST
    close: BARRIER
    confirm: LIME_TERRACOTTA
    cancel: RED_TERRACOTTA
    catalogue: EMERALD
```

| Key              | Default | Meaning                                                   |
| ---------------- | ------- | --------------------------------------------------------- |
| `show-title`     | `true`  | Show the set's name when a player walks up to its display |
| `title-distance` | `6`     | How close they have to be, in blocks                      |
| `icons`          |         | Items used for the store's buttons                        |

The texts are in `plugins/FurnitureStudio/messages.yml` under `store`. Change the currency's name there:

```yaml
store:
  money: "<amount> Gold"
```

Run `/fs reload` after editing.

## Where it is saved

| What                                     | Where                                |
| ---------------------------------------- | ------------------------------------ |
| Sets, prices, sales and displayed pieces | `plugins/FurnitureStudio/store.yml`  |
| What players bought                      | The `housing_unlocks` table in MySQL |

If `store.yml` has a mistake and can't be read, the store closes and nothing is saved over it. Fix the file, then run `/fs reload`.
