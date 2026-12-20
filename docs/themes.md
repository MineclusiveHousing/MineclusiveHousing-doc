# Themes

A **theme** is what a house looks like: a template world you build, plus the plot players may build on, a spawn point, and the biome, sky and weather that go with it. Every house is pasted from a theme, and players can switch their house to another theme from the Housing Menu.

You need at least one theme before players can open houses.

## How it fits together

| Word               | Meaning                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Template world** | A normal Minecraft world folder in `plugins/HousingPlugin/themes/<name>`. This is what gets copied for every house. |
| **Theme**          | A template world plus its plot, spawn, biome, sky and weather. Players pick themes.                                 |
| **Plot**           | The square area inside the theme where the owner may build. Everything outside it is protected.                     |

## 1. Add the template world

1. Build the island in any world (single player is fine). Keep it compact: the island is pasted for every house.
2. Copy that world's folder into `plugins/HousingPlugin/themes/`, for example `plugins/HousingPlugin/themes/forest/`.
3. Check it shows up:

```
/housing theme list
```

The list shows your themes, the world folders that are not themes yet, and which ones are open.

## 2. Open it and make changes

Open a world that is not a theme yet:

```
/housing world import forest
```

Open a theme you already made:

```
/housing world tp forest edit
```

You're teleported into the template.

### Edit and read-only mode

| Mode          | How to get it                                                     | What you can do                  |
| ------------- | ----------------------------------------------------------------- | -------------------------------- |
| **Edit**      | `/housing world import <name>` or `/housing world tp <name> edit` | Build, set up the theme and save |
| **Read-only** | `/housing world tp <name>`                                        | Only look around                 |

In read-only mode you can't build, even if you switch to creative. `/housing theme create`, `register`, `set` and `save` are refused too.

Each admin has their own mode. Someone who only looks can't change the mode of someone who is editing.

### The Theme Editor sidebar

While you're in a template world, the sidebar shows the **Theme Editor** scoreboard:

```
THEME EDITOR
10/18/26 Editor

Template: default
Mode: Edit
Theme: default
Spawnpoint: Set
Carpenter: Next to spawn
Dummies: Shown

/housing theme dummy
/housing theme save
```

It shows the template's name, your mode, whether it's set up as a theme yet, its Carpenter spot, and whether the dummies are showing. Change its title and lines under `scoreboard.template` in `config.yml`, using `<date>`, `<template>`, `<mode>`, `<theme>`, `<spawn>`, `<carpenter>` and `<dummies>`.

### Time of day

The time inside a template world stands still, at sunset by default. Only people in the template see it. Change it in `config.yml`:

```yaml
theme-editor:
  time: sunset
```

Use `dawn`, `day`, `noon`, `sunset`, `night`, `midnight` or a number of ticks. This does not change the sky of the theme itself.

### When you're done

| Command                 | Does                                                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| `/housing theme save`   | Save the template and send everyone in it back to the lobby                                                     |
| `/housing theme unsave` | Close the template without saving and send everyone in it back to the lobby. In read-only mode, only you leave. |

{% hint style="warning" %}
Only `/housing theme save` writes your building. If you leave the server while editing, you come back in the lobby, and anything since your last save is thrown away (the template closes without saving once nobody else is in it).
{% endhint %}

## 3. Create the theme

Stand in the template world, in edit mode, and start the theme setup:

```
/housing theme create forest
```

You get a set of tools in your hotbar:

| Tool                        | Slot | Use                                                                                   |
| --------------------------- | ---- | ------------------------------------------------------------------------------------- |
| **Plot Tool** (stick)       | 1    | Right-click where the plot should be. Its edge is shown in red wool.                  |
| **Resize Tool** (blaze rod) | 2    | Right-click to make the plot bigger, left-click to make it smaller (2 to 255 blocks). |
| **Undo / Redo** (arrows)    | 4, 5 | Step back or forward through size changes.                                            |
| **Save** (lime dye)         | 9    | Right-click when the plot is right.                                                   |

The players' spawn point is the spot where you placed the plot.

After **Save** (or `/housing theme save`), the chat asks you four questions:

1. **Biome**, for example jungle, snowy taiga, desert, plains (type the number)
2. **Sky**: day, night or sunset (type the number)
3. **Weather**: clear, rain, storm or thunder (type the number)
4. **Carpenter**: walk to where the [Carpenter](carpenter.md) should stand, face the way it should face, and type `here`. Type `skip` to put it next to the spawn instead.

Type `cancel` at any question to stop. When the last question is answered the theme is saved, and the red wool preview is removed.

To stop the whole setup at any time:

```
/housing theme cancel
```

{% hint style="info" %}
`/housing theme save` does two things. During the setup it finishes the setup. After the setup, run it again to save what you built and go back to the lobby.
{% endhint %}

The choices offered are set in `config.yml` under `theme-presets` (biomes, skies, weathers). Add any Minecraft biome name there to offer it.

## 4. Set the default theme

New houses start with the default theme. Set it in `config.yml` to the **template folder name**:

```yaml
themes:
  default-theme: forest
```

Then run `/housing reload`.

If no default is set yet, you can also run `/housing theme register <name>` for a theme that already exists: the plugin offers to make it the default and asks you to run the command again within 10 seconds to confirm.

## Quick theme without the setup

```
/housing theme register forest
```

Run it while standing in the template world, in edit mode. It registers the world straight away, finds a safe spawn automatically and gives it a 32×32 plot, with plains, day and clear weather. Use the template folder's name. It's good for a quick test; refine it later with `/housing theme create`.

## Moving the spawn or Carpenter spot

Open the template in edit mode, stand on the new spot (facing the right way) and run:

| Command                        | Sets                                                                |
| ------------------------------ | ------------------------------------------------------------------- |
| `/housing theme set spawn`     | Where players arrive in houses of this theme, and the way they face |
| `/housing theme set carpenter` | Where the Carpenter starts, and the way it faces                    |

Only works for a template that's already a theme. The dummies and the editor scoreboard update straight away. Houses whose owner already moved their Carpenter keep their own spot.

## Checking the spawn and Carpenter spots

While you are in a template world, show stand-ins where players arrive and where the Carpenter stands:

```
/housing theme dummy
```

| Dummy                        | Shows                                                               |
| ---------------------------- | ------------------------------------------------------------------- |
| **\[DUMMY] Spawnpoint**      | Where players arrive in houses of this theme                        |
| **\[DUMMY] Carpenter point** | Where the Carpenter starts (only if the theme has a Carpenter spot) |

They show automatically when you teleport into a template that's already a theme. Run the command to hide them, and again to show them. The dummies glow so they are easy to find, can't be hit, are never saved into the template, and disappear when the template closes.

A template that isn't a theme yet (before its first setup) shows nothing.

If you run the theme setup again while the dummies are showing, run `/housing theme dummy` twice to refresh them.

## Managing themes

| Command                        | Does                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| `/housing theme list`          | List themes and world folders that are not themes yet                                       |
| `/housing theme scan`          | Look for new themes on disk                                                                 |
| `/housing theme remove <name>` | Remove a theme. Run it again within 10 seconds to confirm. The world folder is not deleted. |

Themes are stored in `plugins/HousingPlugin/themes.yml`.

Used to the old commands? See [Moved commands](commands.md#moved-commands).

## Tips

* **Plot size** in the theme is where building starts. Players can buy bigger plots later (see [Economy](economy.md)), and their upgrade follows them to every theme.
* Weather is shown only to players on that island, and rain falls as snow in cold biomes such as snowy taiga.
* Players switching theme keep their house; the island is repasted in place with the new theme's biome, sky and weather.
* Houses use your building changes after `/housing theme save`. No restart is needed.
