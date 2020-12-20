The `remove` command unregisters a specific dimension from the server. Its usage is as follows:

```
/dimensionscalpel remove <dimension>
```

Where `<dimension>` is the dimension id of a dimension to unregister, e.g. `niftydimensionmod:niftydimension`

The minimum permission to use this command is by default 4 (singleplayer world owners with creative mode abilities, and dedicated server admins). This can be adjusted in the [server config](https://github.com/Commoble/dimension-scalpel/wiki/Server-Config).

When unregistering a dimension in this manner, the following should be kept in mind:

* **Ensure your server's save data is backed up before using this command**
* When the dimension is unregistered, all players currently in that dimension will be kicked. It is safe for these players to rejoin the server, as players attempting to log into an invalid dimension will return to the overworld instead.
* The unregistered dimension's world instance will temporarily persist until the server is restarted, but the server will not tick that world.
* Save data for that dimension is *not* deleted, the server simply stops recognizing the dimension. The next time that the server starts while the mod or datapack that added that dimension is present, it is possible for the dimension to be re-registered and re-loaded again, and the original save data will still be present. Datapack-based dimensions are registered when the server starts with the datapack present; most mods will add their dimension in a similar manner, though mods with dynamically-created dimensions may create and register their dimensions as needed during gameplay.
* If it is desired that the save data be deleted, the save folder can be deleted manually; the save folders for custom dimensions are found in the `/dimensions/` folder of your world folder.
* Unregistering a dimension in this manner allows the mod or datapack that added the dimension to be safely removed from the server without triggering [MC-197860](https://bugs.mojang.com/browse/MC-197860). However, certain mods may cause their dimensions to be re-registered during runtime; it is recommended that after removing a dimension, the server be stopped at your earliest convenience so that the mod doesn't reregister the dimension before the mod is removed.
* For safety purposes, vanilla dimensions cannot be unregistered by this command; attempting to invoke this command on a vanilla dimension will fail, and nothing will happen.
** While this command is generally safe to use to unregister dimensions added by datapacks, dimensions added by mods are more dangerous to unregister, as the mod may be making assumptions that dimensionscalpel breaks or does not account for. Ensure your server's save data is backed up before using this command.**


When this command is being used to remove dimensions so that the mod or datapack that added can be safely removed from the server, this is the recommended order to do things in:

* Use the remove command to unregister all dimensions belonging to that mod or datapack(s)
* Stop the server
* Remove the mod or datapack(s) from the server
* Restart the server

Removing the mod or datapack(s) before unregistering the dimension can trigger [MC-197860](https://bugs.mojang.com/browse/MC-197860). If this occurs, the [reset dimension registry](https://github.com/Commoble/dimension-scalpel/wiki/Reset-Dimension-Registry) command can be used to restore your server's dimension registry.

See also the [remove all](https://github.com/Commoble/dimension-scalpel/wiki/Remove-All) command, which unregisters all custom dimensions instead of just one.