Dimension Scalpel is minecraft forge mod that adds several commands for unregistering dimensions.

In Minecraft 1.16.4, the dimension registry is stored in a server's level data; combined with data-driven worldgen, this makes adding custom dimensions very easy. However, removing custom dimensions from a server is trickier due to this bug:
https://bugs.mojang.com/browse/MC-197860

When a mod or datapack that adds a custom dimension is removed from a server, a flaw in the way that the dimension registry is loaded causes the Nether and End dimension to fail to exist, possibly in addition to other custom dimensions that weren't intended to be removed.

This poses a problem for servers that wish to remove mods or datapacks, as if those mods or datapacks add custom dimensions, then removing them can damage the server's level file. The purpose of Dimension Scalpel is to solve these problems.

**Always back up your save data before using Dimension Scalpel to remove and unregister dimensions.**

## Commands

* [remove](https://github.com/Commoble/dimension-scalpel/wiki/Remove)
* remove_all
* reset_dimension_registry
* print

## Configs

* [Server Config](https://github.com/Commoble/dimension-scalpel/wiki/Server-Config)