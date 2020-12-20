Dimension Scalpel is minecraft forge mod that adds several commands for unregistering dimensions.

In Minecraft 1.16.4, the dimension registry is stored in a server's level data; combined with data-driven worldgen, this makes adding custom dimensions very easy. However, removing custom dimensions from a server is trickier due to this bug:
https://bugs.mojang.com/browse/MC-197860

When a mod or datapack that adds a custom dimension is removed from a server, a flaw in the way that the dimension registry is loaded causes the Nether and End dimension to fail to exist, possibly in addition to other custom dimensions that weren't intended to be removed.

This poses a problem for servers that wish to remove mods or datapacks, as if those mods or datapacks add custom dimensions, then removing them can damage the server's level file. The purpose of Dimension Scalpel is to solve these problems.

**Be aware that while this is generally safe to use with databack-based dimensions, removing a dimension adding by a mod may cause strange behaviour due to unforseen assumptions made by that mod. Ensure your save data is backed up before using Dimension Scalpel to remove and unregister dimensions.**

See the sidebar on the right for command listings.