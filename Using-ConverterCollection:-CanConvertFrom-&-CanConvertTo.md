
Additionally `ConverterCollection` contains the methods `CanConvertFrom` and `CanConvertFrom` which take a single type argument, 
to look up and return `true` if any converter was found, else `false` as demonstrated bewlow:

```cs
    var resultCanConvertFromInt = ConverterCollection.CurrentInstance.CanConvertFrom<int>();
    var resultCanConvertToInt = ConverterCollection.CurrentInstance.CanConvertTo<int>();

    Console.WriteLine($"{nameof(resultCanConvertFromInt)}: {resultCanConvertFromInt}");
    Console.WriteLine($"{nameof(resultCanConvertToInt)}: {resultCanConvertToInt}");
```
