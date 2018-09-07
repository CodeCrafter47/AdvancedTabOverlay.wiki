This page discusses the fixed size tab list. To create a fixed size tab list the
 `type` option in the tab list configuration file must be set to `FIXED_SIZE`.
 
--------------------------------------------------------------------------------

### Simple example

![](images/fixed-size-1.png)

```yaml
showTo: all
priority: 1

playerSets: {} # none yet

type: FIXED_SIZE

size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
- 'Slot 1'
- 'Slot 2'
- 'Slot 3'
- 'Slot 4'
- 'Slot 5'
- 'Slot 6'
- 'Slot 7'
- 'Slot 8'
- 'Slot 9'
- 'Slot 10'
```

The size options controls the size of the tab list. Here are some common values:

| Size | Columns | Rows |
| ---- | ------- | ---- |
| 20   | 1       | 20   |
| 30   | 2       | 15   |
| 40   | 2       | 20   |
| 60   | 3       | 20   |
| 80   | 4       | 20   |

The `defaultIcon` and `defaultPing` option are used to configure the icon and
 ping to use for empty slots, and custom slots for which no different icon is
 specified. More on icons and ping will be explained later.

You can try adding more custom slots or changing the size of the tab list by
 yourself now.
 
--------------------------------------------------------------------------------

### Using colors and placeholders in custom slots

You can use [Formatting codes](http://minecraft.gamepedia.com/Formatting_codes) 
 using the `§` or the `&` sign. For all player bound [Placeholders](Placeholders) you must
 use the `viewer` variant of the placeholder.

Example:

![](images/fixed-size-2.png)

```yaml
showTo: all
priority: 1

playerSets:
  all_players: all

type: FIXED_SIZE

size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
- "&aGreen"
- "&bBlue"
- "&cRed"
- "&eYellow"
- "Players: ${playerset:all_players size}"
- "Ping: ${viewer ping}"
- "World: ${viewer world}"

```

In this example the use of color codes has been demonstrated, a player set was
 used to display a player count in a custom slot, and placeholders were used to
 display the ping and world of the player.
 
--------------------------------------------------------------------------------

### Changing ping and icon of a custom slot

In the previous example we used
```yaml
- '&aGreen'
```
to create a custom slot. The above is actually a short form for
```yaml
- {text: '&aGreen'}
```
The long form has the advantage that it allows to change the icon and ping
 of the slot too: 
```yaml
- {text: '&aGreen', icon: 'colors/green.png', ping: 100}
```

Now let's have a look at how we can improve the above example using that
 knowledge:

![](images/fixed-size-3.png)
```yaml
showTo: all
priority: 1

playerSets:
  all_players: all

type: FIXED_SIZE

size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
- {text: "&aGreen", icon: "colors/green.png"}
- {text: "&bBlue", icon: "colors/aqua.png"}
- {text: "&cRed", icon: "colors/red.png"}
- {text: "&eYellow", icon: "colors/yellow.png"}
- {text: "Players: ${playerset:all_players size}", icon: "default/players.png"}
- {text: "Ping: ${viewer ping}", icon: "default/ping.png", ping: "${viewer ping}"}
- {text: "World: ${viewer world}", icon: "MHF_Question"}
```

You can set the icon property to one of the following:

1. The name of a 8x8 pixel .png file you saved in the heads folder, e.g. `colors/blue.png`

2. A player name or uuid. You can use a name which doesn't belong to player to save bandwidth/ see random skins. See <http://www.reddit.com/r/MinecraftHeads/comments/1m1s0g/official_heads_made_by_mojang_marc/> for cool skins/heads.

The ping value represents the ping in milliseconds. Here's a table of all
 values:
 
| Value     | Description          | Image                         |
| --------- | -------------------- | ----------------------------- |
| < 0       | crossed out ping bar | ![](images/ping_bar_-1.png)   |
| 0 - 149   | five bars            | ![](images/ping_bar_0.png)    |
| 150 - 299 | four bars            | ![](images/ping_bar_150.png)  |
| 300 - 599 | three bars           | ![](images/ping_bar_300.png)  |
| 600 - 999 | two bars             | ![](images/ping_bar_600.png)  |
| > 1000    | one bar              | ![](images/ping_bar_1000.png) |

Here's a showcase of the different icons included, some player icons and the different ping values:

![](images/fixed-size-icon-showcase.png)

```yaml
showTo: all
priority: 1

type: FIXED_SIZE

size: 38

defaultIcon: colors/black.png
defaultPing: 1000

components:
- "&nIncluded Icons"
-
- {text: "&0Black", icon: "colors/black.png"}
- {text: "&1Dark Blue", icon: "colors/dark_blue.png"}
- {text: "&2Dark Green", icon: "colors/dark_green.png"}
- {text: "&3Dark Aqua", icon: "colors/dark_aqua.png"}
- {text: "&4Dark Red", icon: "colors/dark_red.png"}
- {text: "&5Dark Purple", icon: "colors/dark_purple.png"}
- {text: "&6Gold", icon: "colors/gold.png"}
- {text: "&7Gray", icon: "colors/gray.png"}
- {text: "&8Dark Gray", icon: "colors/dark_gray.png"}
- {text: "&9Blue", icon: "colors/blue.png"}
- {text: "&aGreen", icon: "colors/green.png"}
- {text: "&bBlue", icon: "colors/aqua.png"}
- {text: "&cRed", icon: "colors/red.png"}
- {text: "&dLight Purple", icon: "colors/light_purple.png"}
- {text: "&eYellow", icon: "colors/yellow.png"}
- {text: "&fWhite", icon: "colors/white.png"}
- {text: "Balance", icon: "default/balance.png"}
- {text: "Clock", icon: "default/clock.png"}
- {text: "Ping", icon: "default/ping.png"}
- {text: "Players", icon: "default/players.png"}
- {text: "Rank", icon: "default/rank.png"}
- {text: "Server", icon: "default/server.png"}
- "&nPlayer Icons"
-
- {text: "MHF_ArrowRight", icon: "MHF_ArrowRight"}
- {text: "MHF_Question", icon: "MHF_Question"}
- {text: "MHF_Chicken", icon: "MHF_Chicken"}
- {text: "Herobrine", icon: "Herobrine"}
- "&nPing"
- {text: "0", ping: 0}
- {text: "150", ping: 150}
- {text: "250", ping: 300}
- {text: "600", ping: 600}
- {text: "1000", ping: 1000}
- {text: "-1", ping: -1}
- {text: "Player (${viewer ping})", ping: "${viewer ping}"}
```
 
--------------------------------------------------------------------------------

### Text alignment

Besides _text_, _icon_ and _ping_ there's a fourth property we can customize
 for a custom slot: The _alignment_ property. Here's a small example showing
 what it does:

![](images/fixed-size-4.png)

```yaml
showTo: all
priority: 1

type: FIXED_SIZE
size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
- {text: "Slot 1", alignment: LEFT}
- {text: "Slot 2", alignment: CENTER}
- {text: "Slot 3", alignment: CENTER}
- {text: "Slot 4", alignment: RIGHT}
```

--------------------------------------------------------------------------------

Next: [Configuration Basics Part 7 - Fixed Size Tablist - Adding Players](Configuration-Basics-Part-7---Fixed-Size-Tablist---Adding-Players)