

For instance, all static functions in `ObjectExtensions` delegate a converter-lookup using the following succinct query:
```cs
    converter = ConverterCollection.CurrentInstance.Get(
                        typeFrom: typeFrom.GetTypeInfo(), 
                        typeTo: typeTo?.GetTypeInfo(),
                        typeArgument: typeArgument?.GetTypeInfo(), 
                        typeBase: typeBase?.GetTypeInfo(), 
                        attributeName: attributeName, 
                        loadOnDemand: true
    );
```

Invoke anywhere via `ConverterCollection.CurrentInstance.Get(...)`. As is generally the case in this library, there are strong and weak overloads available for `Get`.

_Note: `Get` can facilitate the lookup and instantiation of Converters grouped into NameSpaces which are attributed as LoadOnDemand. The lookup logic resides in the file ConverterCollectionLookup.cs.
To prevent instantiation `Get`'s parameter `loadOnDemand` can be set to false, which is set to `false` by default._ 
