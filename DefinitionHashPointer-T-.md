# Summary
`DefinitionHashPointer<T>` is a custom class, that replaces all hashes with respective pointers, which can quickly get their actual values

# Usage
To get value of the pointer, you can call 2 different methods with similar signature <br/>
Example: simply getting value of locale if it's loaded in-memory
```cs
if (someDefinition.Faction.TryGetDefinition(out var destinyFactionDefinition))
{
    // your code goes here
}
```
Example 2: getting value of other locale if it's loaded in-memory
```cs
if (someDefinition.Faction.TryGetDefinitionFromOtherLocale(BungieLocales.EN, out var destinyFactionDefinition))
{
    // your code goes here
}
```

# Misc
If you know the hash of definition you're interested in, you can create an instance of this class and get it's value
```cs
var pointer = new DefinitionHashPointer<DestinyVendorDefinition>(vendor_hash);
pointer.TryGetDefinition(out var actualVendorDefinition);
```