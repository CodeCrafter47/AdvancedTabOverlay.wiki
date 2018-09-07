Custom placeholders can be configured in config.yml (available for all tab lists) and in each tab list yaml file (only available to the specific tab list).

A simple example
----------------

```yaml
customPlaceholders:
  afk_tag:
    !conditional
    condition: ${player essentials_afk}
    true: '&7 | away'
    false: ''
  custom_prefix:
    !switch
    expression: ${player vault_primary_group}
    replacements:
      "admin": "&c[A]&f"
      "mod": "&b[M]&f"
      "vip": "&b[V]&f"
    defaultReplacement: "&7"
```

Putting the above code either in config.yml or in the tablist.yml will make the `${afk_tag}` and `${custom_prefix}` placeholders available.

Example how these placeholders could be used:
```yaml
components:
...
- !players
  ...
  playerComponent: {text: "${custom_prefix}${player name}${afk_tag}", icon: "${player skin}", ping: "${player ping}"}
...
```

Parameters
----------

Custom placeholders can have parameters. Let's enhance the above example by adding a parameter to the placeholders:

```yaml
customPlaceholders:
  afk_tag:
    !conditional
    parameters: 1
    condition: ${%0 essentials_afk}
    true: '&7 | away'
    false: ''
  custom_prefix:
    !switch
    parameters: 1
    expression: ${%0 vault_primary_group}
    replacements:
      "admin": "&c[A]&f"
      "mod": "&b[M]&f"
      "vip": "&b[V]&f"
    defaultReplacement: "&7"
```

Now we can use `${afk_tag viewer}` or `${afk_tag player}` and `${custom_prefix viewer}` or `${custom_prefix player}` depending on the situation.