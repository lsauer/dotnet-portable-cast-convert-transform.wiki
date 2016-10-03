
Converters can be accessed directly through indexes with arguments of `Type` or any integer within the collection range, such that the following statements are all valid:

```cs    
    using System.Linq;

    Converter converter;
    if(ConverterCollection.CurrentInstance.Count > 3)
    {
        converter = ConverterCollection.CurrentInstance[2];
    }

    converter = ConverterCollection.CurrentInstance[typeof(int), typeof(string)];

    // Count the number of converters for a source-conversion type
    converter = ConverterCollection.CurrentInstance[typeof(int)].Count();

```