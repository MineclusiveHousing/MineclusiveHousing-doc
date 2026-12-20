# Permissions

## MineclusiveHousing

| Permission                | Default  | Grants                                                                           |
| ------------------------- | -------- | -------------------------------------------------------------------------------- |
| `housing.use`             | everyone | `/house`                                                                         |
| `housing.vip`             | none     | 3 house slots instead of 1, and the jukebox                                      |
| `housing.plot.<size>`     | none     | Plot size upgrade: `48`, `64`, `96`, `128` (see [Economy](economy.md))           |
| `housing.travel.vip`      | none     | Listed in the Travel menu's VIP channel (change it with `travel.vip-permission`) |
| `housing.atlas.review`    | op       | Review reports in [Atlas](features/atlas.md)                                     |
| `housing.atlas.staff`     | op       | See the Atlas staff queue and decide reports                                     |
| `housing.visit.bypass`    | op       | Enter any house whatever its visiting rule                                       |
| `housing.commands.bypass` | op       | Use any command inside the housing world                                         |
| `housing.gamemode.bypass` | op       | Keep creative or spectator in other houses and after leaving                     |
| `housing.admin`           | op       | `/housing` and admin access to every house                                       |

Reporting with `/atlas report` needs no permission.

{% hint style="info" %}
Test as a **non-op player**. Ops bypass the command list and the game mode protection, and can place furniture without buying it, so they don't see what normal players see.
{% endhint %}

## FurnitureStudio

| Permission              | Default  | Grants                                                                                |
| ----------------------- | -------- | ------------------------------------------------------------------------------------- |
| `furniturestudio.place` | everyone | Buy furniture and place it inside your own house                                      |
| `furniturestudio.edit`  | op       | Build and manage furniture models, and set up the [store](add-ons/furniture-store.md) |
| `furniturestudio.free`  | op       | Place furniture from sets without buying them                                         |

## Example (LuckPerms)

```
/lp group vip permission set housing.vip true
/lp group vip permission set housing.travel.vip true
/lp group vip permission set housing.plot.48 true
/lp group vip permission set housing.plot.64 true
/lp group helper permission set housing.atlas.review true
/lp group moderator permission set housing.atlas.staff true
```
