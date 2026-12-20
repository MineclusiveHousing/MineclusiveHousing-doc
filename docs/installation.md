# Installation

## 1. Requirements

* A Spigot server: **1.21.11** with **Java 21**, or **26.1 and newer** with **Java 25**. The same jar works on both.
* A **MySQL** server and a user that can create databases (or a database your host made for you)
* A **Redis** server (local is fine)
* Optional: PlaceholderAPI, Vault with an economy plugin

## 2. Install the jars

1. Put `MineclusiveHousing-<version>.jar` in `plugins/`.
2. Optional: put `FurnitureStudio.jar` in `plugins/` too.
3. Start the server once so `plugins/HousingPlugin/` is created, then stop it.

{% hint style="warning" %}
When you update, **delete the old MineclusiveHousing jar** before starting the server. Two versions in `plugins/` will both try to load.
{% endhint %}

## 3. Connect MySQL and Redis

Open `plugins/HousingPlugin/config.yml` and fill in your MySQL and Redis details:

```yaml
redis:
  host: localhost
  port: 6379
  password: ""

database:
  host: localhost
  port: 3306
  name: mineclusivehousing
  user: mineclusivehousing
  password: your-password
```

You don't need to create anything in MySQL yourself: on the next start the plugin creates the database named in `database.name` (if it doesn't exist yet) and all its tables.

{% hint style="info" %}
On a hosting panel that gives you a ready-made database, put that database's name, user and password here. The plugin uses it as it is.
{% endhint %}

## 4. Templates and themes

Houses are pasted from **template worlds** in `plugins/HousingPlugin/themes/<name>`. Build or copy a world there, then as an admin:

```
/housing world import <name>         open it in edit mode
/housing theme create <name>         make it a theme players can pick
/housing theme save                  save and return to the lobby
```

In a hurry? Use `/housing theme register <name>` instead of `create`. It picks a spawn and plot for you.

Set `themes.default-theme` in `config.yml` to the theme new houses start with. The full guide, including the theme editor, is on the [Themes](themes.md) page.

## 5. Start and test

Start the server and look at the console. A green message shows which server was found:

```
==================================================
  Mineclusive Housing v<version>
  [+] Detected: Spigot 26.4.1 server
  [+] Loaded: support for 26.x
==================================================
```

A red `[X] Detected` line means your server version is not supported. The plugin then turns itself off.

Join and run `/house`. You should get the My Houses menu and, after clicking a house, arrive on your island.

{% hint style="info" %}
Restart the server after replacing a jar. `/reload` and `/housing reload` do not load new plugin code, and SkinsRestorer and similar plugins do not support `/reload` at all.
{% endhint %}

## Moving a server from 1.21.11 to 26.x

{% hint style="danger" %}
**This cannot be undone.** The server converts its worlds. Back up the whole server folder and the database first.
{% endhint %}

Your themes keep working. Opening one in the theme editor copies it to the new world layout used by 26.x.

Going the other way has limits: a theme that was only saved on a 26.x server can be used for houses on 1.21.11 if all its blocks exist there, but it can't be opened in the editor.
