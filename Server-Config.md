The server config file is located in `/<world>/serverconfig/dimensionscalpel-server.toml`. Each save has its own server config.

This file is generated the first time the server starts. The default serverconfig file is as follows:

```
[commands]
	#Permission level required to use /dimensionscalpel remove and remove_all
	remove_permission = 4
	#Permission level required to use /dimensionscalpel reset_dimension_registry
	reset_permission = 4
	#Permission level required to use /dimensionscalpel print
	print = 2
```

Singleplayer world owners with cheats enabled have permission level 4; by default, /op'd players on servers also have permission 4, though this can be changed in your server's server.properties file.