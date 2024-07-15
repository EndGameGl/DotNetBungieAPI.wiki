# Getting `IBungieClient` instance:
1. Create an instance with your own `IServiceCollection` or without any at all: <br/>
```
var client = BungieApiBuilder.GetApiClient(
                 Action<IBungieClientBuilder> configure,
                 Action<ILoggingBuilder>? loggerConfigurer = null,
                 IServiceCollection? serviceCollection = null);
```
2. Use extension method to inject api client into ASP.Net services: <br/>
```
UseBungieApiClient(
    this IServiceCollection serviceCollection,
    Action<IBungieClientBuilder> configure);
```

# Configuring properties
Client is configured through `Action<IBungieClientBuilder>` which contains following properties:
* `ClientConfiguration` - object that holds most generic settings for API keys etc
    * `ApiKey` - Application API key. You can find one at https://www.bungie.net/en/Application.
    * `ClientId` - Application OAuth client ID. You can find one at https://www.bungie.net/en/Application.
    * `ClientSecret` - Application OAuth client secret. You can find one at https://www.bungie.net/en/Application.
    * `ApplicationScopes` - Only specified scope API operations will be allowed to run in this app.
    * `CacheDefinitions` - Caches definitions to repository if not present currently after fetching from provider.
    * `UsedLocales` - List of available locales, will be used to determine which definitions to load and use
    * `TryFetchDefinitionsFromProvider` - Whether client would attempt to find missing definitions with provider

# Configuring services
Services are configured through `Action<BungieClientConfiguration>` which contains 2 methods for most services:
- UseDefault...
- UseCustom... 
<br/> <br/>
Basic services are used with methods:
- `UseDefaultLogger(Action<DotNetBungieApiLoggerConfiguration> configure)`
- `UseDefaultBungieNetJsonSerializer(Action<DotNetBungieApiJsonSerializerConfiguration> configure)`
- `UseDefaultHttpClient(Action<DotNetBungieApiHttpClientConfiguration> configure)`
- `UseDefaultAuthorizationHandler()`
- `DefinitionProvider` isn't included in this library by default
- `UseDefaultDefinitionRepository(Action<DefaultDestiny2DefinitionRepositoryConfiguration> configure)`