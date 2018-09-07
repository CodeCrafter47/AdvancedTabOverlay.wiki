Now let's add some players to the tab list. This is done using the _players_ component:

![](images/fixed-size-players-2.png)

```yaml
showTo: "true"
priority: 1

playerSets:
  all_players: all

type: FIXED_SIZE

size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
- !players
  playerSet: all_players
  playerComponent: "${player name}"
  morePlayersComponent: '... and ${other_count} others'
```

The `!players` marker tells the plugin that we want to use the _players_
 component at that position. After that marker we need to configure some options
 for the _players_ component.

First there's the `playerSet` option. It is used to configure which
 players are displayed on the tab list by specifying a _player set_.

The `playerComponent` controls the format of the player slot. You can use color
 codes and placeholders to customize it. Note when using 
 [Placeholders](Placeholders) that you should use the `player` variant of the 
 placeholder.

The `morePlayersComponent` option is a custom slot that is displayed if there
 isn't enough space for all players on the tab list:
![](images/more-players-component.png)
 
--------------------------------------------------------------------------------

### Adding back our custom slots

When using the players component we can still use custom slots. Here's how it
 works:

```yaml
showTo: "true"
priority: 1

playerSets:
  all_players: all

type: FIXED_SIZE
size: 80

defaultIcon: colors/black.png
defaultPing: 1000

components:
-
- {text: '&bWelcome', alignment: RIGHT}
- '${viewer name}'
-
-
-
-
-
- !players
  playerSet: all_players
  playerComponent: "${player name}"
  morePlayersComponent: "... and ${other_count} others"
```

And here's how it looks:
![](images/fixed-size-players.png)

 
--------------------------------------------------------------------------------
 
### Adding custom slots at the bottom

Let's see what happens if we add some custom slots below the _players_
 component like this:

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
-
- {text: '&bWelcome', alignment: RIGHT}
- '${viewer name}'
-
-
-
-
-
- !players
  playerSet: all_players
  playerComponent: "${player name}"
  morePlayersComponent: '... and ${other_count} others'
# Adding four more custom slots here:
- "&eFour"
- "&emore"
- "&ecustom"
- "&eSlots"
```

The result of that modification is the following:

![](images/fixed-size-players-3.png)

Not exactly what we want. Now need some way to tell the plugin to move the last
 four custom slots to the bottom. To do that we need to use _spacer_ component:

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
-
- {text: '&bWelcome', alignment: RIGHT}
- '${viewer name}'
-
-
-
-
-
- !players
  playerSet: all_players
  playerComponent: "${player name}"
  morePlayersComponent: '... and ${other_count} others'
# Add the !spacer component
- !spacer
# Adding four more custom slots here:
- "&eFour"
- "&emore"
- "&ecustom"
- "&eSlots"
```

This is finally what we wanted:

![](images/fixed-size-players-4.png)

But how does it work? The spacer component will _occupy up_ as many unused slots
 as it can, which will force our four custom slots to be at the very bottom
 of the tab list.
 
--------------------------------------------------------------------------------

### Further reading

The _players_ component has more options that can used to customize its appearance further.

You can find out about configuring the player order [here](PlayerOrder).

For all possible options of the components read the
 [Component Reference Page](Components).

--------------------------------------------------------------------------------

Next: [Configuration Basics Part 8 - Fixed Size Tablist - The Table Component](Configuration-Basics-Part-8---Fixed-Size-Tablist---Table)