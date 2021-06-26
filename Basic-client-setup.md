# There are two main ways to create api client:
1. BungieApiBuilder.GetApiClient, standalone method to create api client
2. IServiceCollection.UseBungieApiClient, extension method to inject api client into ASP.Net services

# Configuration
Client is configured through `Action<BungieClientSettings>` which contains following methods:
* `AddApiKey(string key)` - adds bungie.net app api key 
* `AddClientIdAndSecret(int id, string secret)` - add bungie.net app id and secret
* `SpecifyApplicationScopes(ApplicationScopes scopes)` - specifies which scopes will be used in app so that unwanted methods wouldn't be called
* `EnableLogging(LogListener.NewMessageEvent onLog)` - enables logging in client and adds listener for logging
* `SetAppConcurrencyLevel(int level)` - sets up concurrency levels for Concurrent Dictionaries for definition repository
* `SetLocales(BungieLocales[] locales)` - Specifies which locales can be loaded in this app.
* `ExcludeDefinitionsFromLoading(DefinitionsEnum[] definitions)` - Specifies which definitions will be ignored from loading
* `PremapDefinitions()` - instructs repository to map all `DefinitionsHashPointer<T>` after loading definitions.
* `LoadAllDefinitionsOnStartup(bool waitEverythingToLoad)` - instructs client to load all definitions from provider on startup
* `UseDefinitionProvider(DefinitionProvider provider)` - instructs client to use specific `DefinitionProvider`
* `TryLoadManifestVersion(string version)` - Forces app to look up different manifest version available to load
* `SetUpdateBehaviour(bool shouldCheckUpdates, bool keepOldVersions)` - Sets up how manifest updater will work.
* `UseDefaultProvider(string filePath)` - uses default definition provider (sqlite)