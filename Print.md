The print command displays the contents of the server's world registry or dimension registries. There are two arguments for this command:

```
/dimensionscalpel print worlds
/dimensionscalpel print dimensions
```

The minimum permission to use this command is by default 2 (creative mode). This can be adjusted in the [server config](https://github.com/Commoble/dimension-scalpel/wiki/Server-Config).

Printing `worlds` displays the id of each world known to the server. Printing `dimensions` displays the id of each dimension in the server's dimension registry.

Under normal circumstances, these two registries should have the same set of ids. If there are differences between them, it may indicate that something strange has happened.