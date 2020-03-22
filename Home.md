Welcome to the AdvancedTabOverlay wiki!

_This plugin is in an early stage of development. Not everything is working perfectly yet. You can help by testing the plugin and providing feedback to the developer._

_This documentation is work-in-progress to, some parts might be missing. You can help by filling in these._

Getting Started
===============

Things you need
---------------

* A Spigot server (version 1.8 or above)
* ProtocolLib (latest version)
* The AdvancedTabOverlay plugin itself ([dev-builds on my jenkins](https://ci.codecrafter47.de/job/AdvancedTabOverlay/))
* Vault (optional, required to display prefixes, etc.)

Basic Information
-----------------

These pages provide you with a variety of useful information to help new users setting up the plugin. The provided Configuration Examples can help you setup a nice looking tab list in no time. And the Lists of Commands, Permissions and Placeholder can be used as Reference whenever you're working with the plugin.

* [Global configuration options (`config.yml`)](GlobalConfiguration.md)
* [List of Commands and Permissions](Commands.md)
* [List of Placeholders](Placeholders.md)
* [Configuration Examples](Examples.md)
* Comparison with BungeeTabListPlus

Tab List Configuration
======================

The following pages provide you with the knowledge required to manipulate the configuration files. It is recommended that you read all of 
those before you start configuring the plugin.

* [Part 1: Overview](Configuration-Basics-Part-1---Overview)
* [Part 2: Tablist configuration file structure](Configuration-Basics-Part-2---Tablist-Configuration-File)
* [Part 3: Header and Footer](Configuration-Basics-Part-3---Header-and-Footer)
* [Part 4: Player sets](Configuration-Basics-Part-4---Player-sets)
* [Part 5: Dynamic Size Tablist](Configuration-Basics-Part-5---Dynamic-Size-Tablist)
* [Part 6: Fixed Size Tablist - Introduction](Configuration-Basics-Part-6---Fixed-Size-Tablist-Introduction)
* [Part 7: Fixed Size Tablist - Adding Players](Configuration-Basics-Part-7---Fixed-Size-Tablist---Adding-Players)
* [Part 8: Fixed Size Tablist - The Table Component](Configuration-Basics-Part-8---Fixed-Size-Tablist---Table)

Advanced Configuration
======================

These pages cover some more advanced topics. You can read them in any order. It is however recommended you read the basic topics above before reading any of the advanced pages.

* [Hidden Players](Hidden-Players)

  Learn how to remove vanished players from the tab list.

* [Text Alignment and Cutting Off Long Text](Alignment-and-Long-Text)

  Understand how text alignment works and how to cut off long text.

* [Animations](Animations)

  Learn how to animate text in slots.

* [Integrating with PermissionsEx](PermissionsEx)

  Display the prefix and suffix from PermissionsEx in the tab list and sort players by their permissions group.

* [Using PlaceholderAPI placeholders](PlaceholderAPI)

  Get access to over 1000 additional placeholders using PlaceholderAPI.

* [Sorting players](PlayerOrder)

  Players can be ordered by many different criteria. They can be sorted alphabetically, by rank or by their faction just to name a few options.

* [Custom placeholders](CustomPlaceholders)

  Custom Placeholders are a powerful mechanism to customize the tab list even further.

* [Multiple Tablists](MultipleTablists)

  You can have different tab lists for specific worlds, players, ranks, Minecraft versions, etc.

* [The `DYNAMIC_SIZE_FIXED_COLUMNS` tab list type](DYNAMIC_SIZE_FIXED_COLUMNS)

  The `DYNAMIC_SIZE_FIXED_COLUMNS` tab list type is the third available tab list type. It is similar to the `FIXED_SIZE`
  tab list type. It keeps the number of columns constant while automatically adjusting the number of rows to fit the content.
  You can create custom slots and configure the content of the tab list freely, the same way it's possible when using the `FIXED_SIZE` tab list type.

Special pages
=============

These are rather technical. Unless you're a developer you probably won't be able make much out of them.

* [List of all Components](Components)
  
  List of all Components and respective options.
  
* [Expression syntax](Expressions)

  Very technical description of the expression syntax.

Developer Resources
===================

There's no API yet. Or maybe there is and it's just not documented. How would I know?
