
The following example will list all loaded and instanced converters currently residing within the collection, however none which are back-listed by means of a `ConverterAttribute` 
parameter set to lazy or on-demand Loading. Such converters are added to the collection only upon a request to their particular namespace collection set in the attribute.

```cs
    var cc = ConverterCollection.CurrentInstance;
    // list all converters
    foreach(var item in cc)
    {
        Console.WriteLine(item);
    }

```

This loop should yield a result that is similar to the abbreviated listing below, wherein `Converter`2` is a converter instance not specifying an Argument-Type (i.e. set to `object`):

```cs

    Converter`2[(Object, Object) => Int32] BaseType: ConverterDefaults, Attribute: [...]
    Converter`2[(Object, Object) => UInt32] BaseType: ConverterDefaults, Attribute: [...]
    Converter`2[(Object, Object) => Char] BaseType: ConverterDefaults, Attribute: [...]
    Converter`2[(Object, Object) => Boolean] BaseType: ConverterDefaults, Attribute: [...]
    Converter`2[(Object, Object) => Byte] BaseType: ConverterDefaults, Attribute: [...]
    Converter`2[(Object, Object) => SByte] BaseType: ConverterDefaults, Attribute: [...]
    ...
```

_LINQ_ is fully applicable to the collection. For instance, you may loop over all results at any time such as:
 `foreach(var item in cc.WithFrom(typeof(Point))).WithToIsGenericType()` 

 This will lookup and single out all converters with a source type of `Point` and any target type that is comprised out of generic parameters.

 _Note: Many queries are deferred and are not applied and executed until an Enumerator, Count, ToArray, etc is requested.__

