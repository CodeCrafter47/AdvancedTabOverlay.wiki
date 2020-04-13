A custom placeholder is a new placeholder that is created in the config.
Custom placeholders can
 * be simple aliases,
 * add complex based on placeholders,
 * create animations or
 * do some basic calculations.

### Creating Custom Placeholders

Custom placeholders can be in the `customPlaceholders` section in `config.yml` as well as in the `customPlaceholders` section of each tab list configuration file.
Custom placeholders created in `config.yml` can be used in all tab list configuration files.
Custom placeholders created in a tab list configuration file can only be used in that file.

Each custom placeholder consists of
 * a name,
 * a type tag and
 * options specific to the custom placeholder.
 
The basic schema of the `customPlaceholders` looks like this:

```yaml
customPlaceholders:
  name:
    !tag
    option: value
    option: value
  name:
    !tag
    option: value
    option: value
  ...
```

_Example:_
```yaml
customPlaceholders:
  afk_tag:
    !conditional
    condition: ${player essentials_afk}
    true: "&7|&oaway"
    false: ""
```
In the example above the name of the custom placeholder is `afk_tag`, the type tag is `!conditional`, and we set the three options `condition`, `true` and `false`.
That creates the `${afk_tag}` placeholder, which will be replaced with `&7|&oaway` if the player is afk.

### Different Types of Custom Placeholders

The following types of custom placeholders are available:

1. #### `!conditional`

    The `!conditional` custom placeholder is replaced with one of two replacements depending on a condition.
    It offers the following options for customization:
    
    * ##### `condition`
    
        The `condition` option is a boolean expression deciding which replacement is used.
        You can use placeholders and compare them using operators such as `=`, `<` or `>` to create the condition.
        
        Additional information on creating expressions is available on the [Expression Syntax](Expressions) page.
        
    * ##### `true`
    
        The `true` option sets the replacement text to be used if the condition is true.
        You can use formatting codes and placeholders.
        
    * ##### `false`
    
        The `false` option sets the replacement text to be used if the condition is false.
        You can use formatting codes and placeholders.
        
    * ##### `parameters`
    
        The optional `parameters` option allows creating a custom placeholder with parameters.
        The `parameters` option must be set to the number of parameters the placeholder accepts.
        You can use `%0`, `%1`, ... in the other options to refer to the first, second, ... parameter.
        When using the custom placeholder you can specify parameters by adding them after the placeholder name, separated by spaces: `${name param1 param2 ...}`.
        
        Note that the first parameter is `%0`.
        If you have e.g. `parameters: 5` the last parameter is `%4`.
        So if you were to use `%5` somewhere it will not be replaced since you have only 5 (not 6) parameters.
        If you use the placeholder with more parameters that its number of parameters, the last parameter will also contain all the additional parameters.
        
    _Schema:_
    ```yaml
    <name>:
      !conditional
      parameters: <Number>
      condition: <Expression>
      true: <Text>
      false: <Text>
    ```
        
2. #### `!switch`

    The `!switch` custom placeholder maps the results of an expression, typically a placeholder, to an arbitrary replacement text.
    It is often used to create custom prefixes specific to the tab list.
    The `!switch` custom placeholder offers the following options for customization:
    
    * ##### `expression`
    
        The `expression` option is an expression which is evaluated to select the replacement.
        The result of evaluating the expression is text.
        In many cases the expression consists just of a single placeholder.
        However, that is not required.
        You can also concatenate multiple placeholders using the `.` operator.
        
        Additional information on creating expressions is available on the [Expression Syntax](Expressions) page.
    
    * ##### `replacements`
    
        The `replacements` options defines a map of different replacements for the `!switch` custom placeholder.
        The replacement for the `!switch` custom placeholder is selected by
        1. evaluating the expression and
        2. looking up a replacement for its value in the `replacements` map.
    
        _Example:_
        
        Assuming you set up the `expression` to return the players group, you can have the placeholder return small tags suitable as prefixes using the following code:
        ```yaml
        replacements:
          "admin": "&c[A]&f"
          "mod": "&b[M]&f"
          "vip": "&b[V]&f"
        ```
    
    * ##### `defaultReplacement`
    
        The `defaultReplacement` option defines the replacement text to be used when there is no suitable replacement in the `replacements` map.
        
    * ##### `parameters`
    
        The optional `parameters` option allows creating a custom placeholder with parameters.
        Refer to the `!conditional` custom placeholder type for more information.
        
    _Schema:_
    ```yaml
    <name>:
      !switch
      parameters: <Number>
      expression: <Expression>
      replacements:
        <value>: <Text>
        <value>: <Text>
        ...
      defaultReplacement: <Text>
    ```

3. #### `!animated`

    The `!animated` custom placeholder allows creating animations in a simple way.
    It has the following options:
    
    * ##### `elements`
    
        The `elements` is a list of replacement texts for the `!animated` custom placeholder.
        The replacements will be used one at a time and cycled through at a configurable interval.
    
    * ##### `interval`
    
        The `interval` options controls the interval (in seconds) after which the plugin will switch to the next replacement.
        
    * ##### `randomize`
    
        The optinal `randomize` option can be set to either `true` or `false`.
        Not setting it has the same effect as setting it to `false`.
        When `randomize` is set to `true` the different replacements will be displayed in random order, otherwise they will be cycled through from top to bottom.
        
    * ##### `parameters`
    
        The optional `parameters` option allows creating a custom placeholder with parameters.
        Refer to the `!conditional` custom placeholder type for more information.
        
    _Schema:_
    ```yaml
    <name>:
      !animated
      parameters: <Number>
      elements:
        - <Text>
        - <Text>
        ...
      interval: <Number>
      randomize: <true/false>
    ```
   
4. #### `!compute`

    The `!compute` custom placeholder can be used to perform some simple calculations.
    It is simpler to use than the other types of custom placeholders as it does not have any options.
    You just need to provide a name and the expression to be computed.
    In the expression you can use placeholders and basic math operators such as `+`, `-`, `*` and `/`.
    
    Additional information on creating expressions is available on the [Expression Syntax](Expressions) page.
    
    _Schema:_
    ```yaml
    <name>:
      !compute
      <Expression>
    ```
   
    _Example:_
    
    The following example creates the ${health_percentage} placeholder, which can be used to display the health as a percentage value.
    ```yaml
    health_percentage:
      !compute
      (${viewer health} / ${viewer max_health}) * 100
    ```
   
5. #### Alias

    The alias custom placeholder type is event more simple.
    It does not even have a tag.
    You just need to specify the name and the text that should replace the custom placeholder.
    
    _Schema:_
    ```yaml
    <name>: <Text>
    ```
   
### Useful Custom Placeholders

In the following you will find several useful custom placeholders which you can add to your own configuration.

#### The `${afk_tag}` Placeholder

The `${afk_tag}` custom placeholder created by the following code can be used to display whether a player is afk.

```yaml
customPlaceholders:
  # ...
  afk_tag:
    !conditional
    condition: ${player essentials_afk}
    true: "&7|&oaway"
    false: ""
```

The `${afk_tag}` custom placeholder works as follows:
1. The condition is evaluated to determine whether the player is afk.
2. The custom placeholder is replaced with the text specified by either the `true` or the `false` option, depending on whether condition is fulfilled.

After adding the code of the `afk_tag` placeholder to the `customPlaceholders` section of your config, you can use it by adding `${afk_tag}` to the `playerComponent` option, in the following example shown for displaying players using the `!players` component:
```yaml
- !players
  # ...
  playerComponent: "${player name}${afk_tag}"
```

##### Changing the Text

Now if we want to display `&7|&oAFK` instead of `&7|&oaway` to identify AFK players we can do that by changing the `true` option of the `afk_tag` custom placeholder:
```yaml
customPlaceholders:
  # ...
  afk_tag:
    !conditional
    condition: ${player essentials_afk}
    true: "&7|&oAFK"
    false: ""
```

##### Using a Different AFK Plugin

Let's assume you're not using Essentials but CMI to provide the AFK functionality.
Now there's no built-in placeholder for CMI, however we can use the one provided by PlaceholderAPI (assuming it's installed).
However the `cmi_user_afk` placeholder from PlaceholderAPI has one small problem.
It doesn't evaluate to `true` or `false` like the `essentials_afk` placeholder does.
Instead, it evaluates to `§6True` if the player is AFK.
As you can see it's uppercase and there's a color code.
This is good if you want to display the placeholder just like that, but it doesn't work well with the Custom Placeholder mechanic.
To _fix_ this issue we can change the condition to check if the output of the `cmi_user_afk` placeholder is `§6True`. This leads to the following code:

```yaml
customPlaceholders:
  # ...
  afk_tag:
    !conditional
    condition: ${player cmi_user_afk} == "§6True"
    true: "&7|&oaway"
    false: ""
```

#### Adding a `${vanish_suffix}` Placeholder

The `${vanish_suffix}` custom placeholder works similar to the `${afk_tag}` custom placeholder and can be used to add a suffix to all vanished players, such that staff who can see other vanished players can tell who is vanished.

```yaml
customPlaceholders:
  vanish_suffix:
    !conditional
    condition: ${player is_hidden}
    true: "&b|v"
    false: ""
```

Using the `${player is_hidden}` placeholder in the condition makes this custom placeholder work with all vanish plugins supported by AdvancedTabOverlay.
Have a look at the [Hidden Players](Hidden-Players) page for more information on vanish support.

#### The `${viewer_colored_ping}` Placeholder

In this example we look at how we can add a color code to the ping depending on how good it is.
The following table shows the desired color scheme:

| Ping | Color |
| ---- | ----- |
| 0 to 49 | Green |
| 50 to 149 | Yellow |
| 150 and above | Red |

Now we have three cases, but using a single conditional placeholder we can only distinguish two cases.
We solve this problem by using two conditional placeholders.

The first placeholder `viewer_colored_ping0` will check whether the ping is less than 50 and then color it either green or yellow:
```yaml
customPlaceholders:
  viewer_colored_ping0:
    !conditional
    condition: ${viewer ping} < 50
    true: "&a${viewer ping}"
    false: "&e${viewer ping}"
```

The second placeholder `viewer_colored_ping` will check if the ping is less than 150. If so it'll let the first placeholder do its job, otherwise it'll color the ping in red.
```yaml
  viewer_colored_ping:
    !conditional
    condition: ${viewer ping} < 150
    true: ${viewer_colored_ping0}
    false: "&c${viewer ping}"
```

Now the second placeholder can be used in the config to display the ping in different colors:
```yaml
- "&cPing: ${viewer_colored_ping}ms"
```

##### Create a Generalized Version using Parameters

![](images/example_ping.png)

The `${viewer_colored_ping}` we just created always displays the ping of the player looking at the tab list.
Here we'll look at how we can generalize it so we can also use it do display the ping of players displayed on the tab list.
For the purpose we add a parameter to our custom placeholder.
This can be done by just telling the plugin that this placeholder has one parameter.

```yaml
customPlaceholders:
  colored_ping0:
    !conditional
    parameters: 1
    condition: ${%0 ping} < 50
    true: "&a${%0 ping}"
    false: "&e${%0 ping}"
  colored_ping:
    !conditional
    parameters: 1
    condition: ${%0 ping} < 150
    true: ${colored_ping0 %0}
    false: "&c${%0 ping}"
```

If we use that placeholder we have to specify a parameter.
So if we use it as `${colored_ping viewer}` then `viewer` is the parameter and the plugin will replace all the `%0` in the placeholder definition with `viewer`.
Thus we can see that `${colored_ping viewer}` is exactly the same as the `${viewer_colored_ping}` placeholder from the previous section.

In the above example `${colored_ping viewer}` to display the ping in the header:
```yaml
header:
- "&cWelcome &f${viewer name} &6| &fPing: ${colored_ping viewer}"
```

To display the ping of the players on the tab list we use `player` as parameter:
```yaml
playerComponent: "${player name} ${colored_ping player}"
```

#### Creating Custom Prefixes - `${custom_prefix}`

In this example we use the `!switch` custom placeholder type, to create custom prefixes different to the ones from your permission plugin for use in the tab list.

```yaml
customPlaceholders:
  # ...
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

You can edit everything after `replacements:` to suit your needs.

Then you can use the following placeholders:

| Placeholder                     | Description                                                           |
| ------------------------------- | --------------------------------------------------------------------- |
| `${custom_prefix viewer}` | Prefix of the player viewing the tab list.                                  |
| `${custom_prefix player}` | Prefix of a player listed in the tab list. For use in the `playerComponent` |

To display the custom prefix for each player in the tab list add the `${custom_prefix player}` custom placeholder before the name:
```yaml
playerComponent: "${custom_prefix player}${player name}"
```
