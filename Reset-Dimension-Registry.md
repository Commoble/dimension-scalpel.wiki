When the server's dimension registry becomes corrupted due to [MC-197860](https://bugs.mojang.com/browse/MC-197860), the `reset_dimension_registry` can be used to restore it. The usage of this command is as follows:

```
/dimensionscalpel reset_dimension_registry
```

The command has no arguments.

The minimum permission to use this command is by default 4 (singleplayer world owners with creative mode abilities, and dedicated server admins). This can be adjusted in the [server config](https://github.com/Commoble/dimension-scalpel/wiki/Server-Config).

Using this command will first unregister any existing custom dimensions via [remove all](https://github.com/Commoble/dimension-scalpel/wiki/Remove-All), and then replace the dimension registry with a fresh registry containing the overworld, nether, and end dimensions. Save data is not affected; the server's save data for these worlds will continue to be used.

After running this command, the server should be restarted to ensure that no side effects from recreating the registry occur.

**Due to technical issues, the server will not re-register custom dimensions from mods and datapacks until the server is restarted a second time. To reiterate: After using this command, the server must be restarted twice in order for custom dimensions to load.**