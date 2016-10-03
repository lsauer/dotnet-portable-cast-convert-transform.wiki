
Other than a minor performance hit owing to re-instancing, the `ConverterCollection` can be destroyed at any time, in accordance with occasional 
need of multi-threaded server environments e.g. in stateless web-scripts.

```cs
    Console.WriteLine(true.CastTo<string>());
    Console.WriteLine(true.ConvertTo<string>(1337, true));

    //dispose such as through a loss of application context or state
    ConverterCollection.CurrentInstance.Dispose();

    Console.WriteLine( ((double)200.3).CastTo<string>()) ;
    Console.WriteLine( 5 + 200.3 .CastTo<string>("1337") );
```
