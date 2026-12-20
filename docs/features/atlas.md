# Atlas

Atlas lets your community help keep houses safe. Players report a house or a player, reviewers watch a replay of what happened and give a verdict, and staff make the final decision.

Open it with `/atlas` or with the map in the [Housing Menu](housing-menu.md).

## How it works

1. A player reports a house, or a player in it. The last moments in that house are saved as a replay.
2. Reviewers watch the replay and give a verdict.
3. After 5 verdicts (you can change this) the report is marked ready, and online staff get a message.
4. Staff uphold or dismiss the report.

{% hint style="info" %}
Atlas does not punish anyone. When staff uphold a report, the report closes and the result is written to the house's audit log. Any kick, ban or rebuild is up to your staff.
{% endhint %}

## Reporting

Stand in the house and run `/atlas report`, or open Atlas and click **Report**. Then pick what to report:

| Report             | Reasons                                                                        |
| ------------------ | ------------------------------------------------------------------------------ |
| **The house**      | Inappropriate build, inappropriate name or tag, offensive signs or text, other |
| **A player in it** | Griefing, cheating, inappropriate chat, inappropriate behavior, other          |

* Everyone can report. No permission is needed.
* You can't report your own house, but you can report players in it.
* After a report, players wait a minute before they can send another one.
* The same player can't report the same thing twice within 24 hours.

Reports about the same house or player are added to one open case.

## Reviewing

Reviewers need `housing.atlas.review`. Open Atlas and click **Review Reports**. Atlas picks an open report that you did not make, did not judge yet and that is not about you, then takes you to the house.

The replay plays inside the house:

* The reported player glows and is called **Suspect**. If the house itself was reported, its owner is the Suspect.
* Everyone else is called **Player 1**, **Player 2** and so on.
* You and the real players in the house can't see each other.
* You can fly, but you can't chat or change anything.
* Your own items are put away and given back when you leave.

### Hotbar controls

Right-click to use them.

| Slot | Control                | Does                                                      |
| ---- | ---------------------- | --------------------------------------------------------- |
| 1    | **Teleport to Player** | Pick a player in the replay and go to them                |
| 2    | **Decrease Speed**     | Slower, down to 0.25x                                     |
| 3    | **Backwards**          | Jump back, 10 seconds by default                          |
| 4    | **Pause / Resume**     | Stop or continue. At the end, it starts the replay again. |
| 5    | **Forwards**           | Jump forward, 10 seconds by default                       |
| 6    | **Increase Speed**     | Faster, up to 4x                                          |
| 8    | **Submit a Verdict**   | Give your verdict. For staff this opens the Staff Queue.  |
| 9    | **More**               | Change how far the arrows jump, see the reason, or leave  |

A bar at the top of the screen shows the time and the speed.

Saw someone else break the rules? Right-click that player in the replay, then click the anvil to report them too.

### Verdicts

| Verdict                    | Choose it when                        |
| -------------------------- | ------------------------------------- |
| **Evidence Without Doubt** | This clearly breaks the rules         |
| **Insufficient Evidence**  | Nothing is wrong, or you are not sure |
| **Skip This Report**       | You want to leave without a verdict   |

Afterwards you go back to the lobby. **Your Verdicts** in the Atlas menu shows how many you gave. Your accuracy appears once staff have decided 10 of them.

A report without a replay can still be reviewed: look around the house, then run `/atlas` to give your verdict.

## Staff queue

Staff need `housing.atlas.staff`. Open Atlas and click **Staff Queue**. It shows the open reports with the real names, the reason, the number of reports and the verdicts. Reports with enough verdicts come first and are shown as gold blocks.

| Click               | Does                              |
| ------------------- | --------------------------------- |
| Left-click          | Watch the replay, with real names |
| Shift + left-click  | Uphold the report                 |
| Shift + right-click | Dismiss the report                |

Staff don't have to wait for enough verdicts. Closing a report deletes its replay.

## Permissions

| Permission             | Default | Allows                                  |
| ---------------------- | ------- | --------------------------------------- |
| `housing.atlas.review` | op      | Review reports and give verdicts        |
| `housing.atlas.staff`  | op      | Open the staff queue and decide reports |

Only ops can review at first. Give `housing.atlas.review` to the players you trust.

## Settings

In `config.yml`:

```yaml
atlas:
  enabled: true
  verdicts-needed: 5
  accuracy-after: 10
  replay:
    enabled: true
    seconds: 60
    skip-seconds: 10
    record-chat: true
```

| Key                   | Default | Meaning                                                         |
| --------------------- | ------- | --------------------------------------------------------------- |
| `enabled`             | `true`  | Turn Atlas on or off                                            |
| `verdicts-needed`     | `5`     | Verdicts a report needs before it is ready for staff            |
| `accuracy-after`      | `10`    | Decided verdicts before a reviewer sees their accuracy          |
| `replay.enabled`      | `true`  | Record replays. When `false`, reports are saved without one.    |
| `replay.seconds`      | `60`    | How much of the past is saved with a report (10 to 300 seconds) |
| `replay.skip-seconds` | `10`    | How far back and forward jump                                   |
| `replay.record-chat`  | `true`  | Include chat in replays. Set it to `false` to leave chat out.   |

## What is saved

While a house is open, its last 60 seconds are kept in memory: where players were, what they held, arm swings, blocks placed or broken by hand, and chat. Nothing is stored until someone reports. Then the replay is saved in your MySQL database, and deleted when staff close the report.

## Limits

* **The house must be open to review it.** Reports about closed houses wait until the owner opens the house again.
* **Not everything is recorded.** Pro Tools edits, buckets, explosions and other changes that are not a block placed or broken by hand don't show in a replay.
* The replay plays in the house as it is now. Changes that were not recorded are not put back.
