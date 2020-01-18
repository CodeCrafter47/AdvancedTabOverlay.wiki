A _player set_ is a named subset of your players. Player sets are used by the 
 plugin to display players and player counts in the tab list.

Player sets are configured in the tab list configuration file. A simple _player
 set_ containing all players can be created like this:
 
```yaml
playerSets:
  all_players: all
```

The above line creates a playerSet called `all_players` that contains all players.

Now you could use the _player set_ to display the number of players on your 
 server in the footer of the tab list:
```yaml
footer:
- '&7Total players:&f ${playerset:all_players size}'
```

As you can see from the example the `${playerset:all_players size}` placeholder
 is used to display the number of players in the _player set_. This works the
 same for all _player sets_: The `${playerset:<name> size}` placeholders
 displays the number of players in a particular _player set_.

Let's create a _player set_ that only contains players on a specific world. For
 this example it is assumed that there is a world called `lobby`.
 
```yaml
playerSets:
  all_players: all
  lobby: ${player world} == "lobby"
```

Now that isn't too difficult. Let's create a _player set_ for a `survival`
 world, that also contains players on the `survival_nether` and `survival_the_end` worlds:
 
```yaml
playerSets:
  all_players: all
  lobby: ${player world} == "lobby"
  survival: ${player world} == "survival" or ${player world} == "survival_nether" or ${player world} == "survival_the_end"
```

That long line doesn't look very nice, we can split it across three lines to increase readability:

```yaml
playerSets:
  all_players: all
  lobby: ${player world} == "lobby"
  survival: |
    ${player world} == "survival" or 
    ${player world} == "survival_nether" or 
    ${player world} == "survival_the_end"
```

Let's use these to display player counts in the footer:
```yaml
footer: |-
        &7Total players:&f ${playerset:all_players size}
        Lobby: ${playerset:lobby size} | Survival: ${playerset:survival size}
```

Now a word on using [Placeholders](Placeholders) when creating a _player 
 set_. You usually want to use `player` variant of the placeholder when creating
 a condition that a player must fulfill to be part of the player set.

Last but not least we create a _player set_ that contains all admins. For this
 example all players in either that `admin` or `owner` permission group are
 considered admins:
 
```yaml
playerSets:
  all_players: all
  lobby: ${player world} == "lobby"
  survival: |
      ${player world} == "survival" or 
      ${player world} == "survival_nether" or 
      ${player world} == "survival_the_end"
  admins: ${player vault_primary_group} == "admin" or ${player vault_primary_group} == "owner"
```

To increase readability the complex definitions can be split up over multiple lines:
 
```yaml
playerSets:
  all_players: all
  lobby: ${player world} == "lobby"
  survival: |
      ${player world} == "survival" or 
      ${player world} == "survival_nether" or 
      ${player world} == "survival_the_end"
  admins: |
      ${player vault_primary_group} == "admin"
      or ${player vault_primary_group} == "owner"
```

--------------------------------------------------------------------------------

Next: [Configuration Basics Part 5 - Dynamic Size Tablist](Configuration-Basics-Part-5---Dynamic-Size-Tablist)
