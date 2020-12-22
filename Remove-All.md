The `remove_all` command unregisters all custom dimensions from the server's dimension registry. Vanilla dimensions will not be affected. Its usage is as follows:

```
/dimensionscalpel remove_all
```

The command has no arguments.

The minimum permission to use this command is by default 4 (singleplayer world owners with creative mode abilities, and dedicated server admins). This can be adjusted in the [server config](https://github.com/Commoble/dimension-scalpel/wiki/Server-Config).

The rules and caveats for using this command are the same as that of the [remove command](https://github.com/Commoble/dimension-scalpel/wiki/Remove); this command merely unregisters every custom dimension instead of just one.

As with the remove command, the save data of the worlds for the removed dimensions will not be removed, and the next time the server starts, any still-existing mods or datapacks that add dimensions will re-register their dimensions as needed.