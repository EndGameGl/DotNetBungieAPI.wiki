# Summary

Currently there is no default `DefinitionProvider`, but there's a package `DotNetBungieAPI.DefinitionProvider.Sqlite`, which can be used to work with json definitions in `.sqlite` files

## DotNetBungieAPI.DefinitionProvider.Sqlite
To use Sqlite provider you must do following:
```
using DotNetBungieAPI.DefinitionProvider.Sqlite;

...
(while configuring bungie client)
configuration.DefinitionProvider.UseSqliteDefinitionProvider(settings => { ... });
...
```

Available settings:
- `ManifestFolderPath` - Tells provider where to store manifest files
- `PreferredManifestVersion` - if you have a version (already stored) you want to load, you want to specify it's id here
- `TryLoadExactVersion` - will attempt to load exact version if `PreferredManifestVersion` is specified
- `FetchLatestManifestOnInitialize` - calls `GetManifest` on `Initialize` call
- `AutoUpdateManifestOnStartup` - performs all required operations to update manifest files on `Initialize` call
- `DeleteOldManifestDataAfterUpdates` detelets all outdated manifest files and new one was downloaded
