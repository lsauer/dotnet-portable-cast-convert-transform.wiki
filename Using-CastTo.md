
Use _Cast_ whenever an unrestricted Type A is to be changed in an unrestricted Type B, without an inferred particular relationship or complexity.   
Use _TryCast_ to prevent raising exceptions during the invocation of the custom _conversion-logic_.

```cs
    string oneHundredOne = "101";
    int value = oneHundredOne.CastTo<int>(1337);
    Console.WriteLine(value);
```

Following are further examples, demonstrating that the `ConverterCollection` can be disposed at any time,  
as long as the converters are discoverable through attributes in the included assemblies.

```cs

    Console.WriteLine(100.2323.CastTo<string>());
    Console.WriteLine("100.2323".CastTo<float>());

    ConverterCollection.CurrentInstance.Dispose();

    Console.WriteLine(true.CastTo<string>());
    Console.WriteLine(true.ConvertTo<string>(1337));
```

```cs
    Console.WriteLine( ((double)200.3).CastTo<string>()) ;
    Console.WriteLine( 5 + 200.3 .CastTo<string>("1337") );
```

The libraries numerous method overloads allow flexibility towards personal code styles whilst remaining strongly descriptive.

```cs
    var aString = "255s";

    var aByte1 = aString.CastTo(255);
    var aByte2 = aString.CastTo(new int());
    var aByte3 = aString.CastTo<string, byte>();
    var aByte4 = aString.CastTo<byte>();
    var aByte5 = aString.CastTo<byte>(255);

```

Treatment of `Nullables<>` is complicated as boxing a non-null nullable value type boxes the value type itself (See References at the end).    
`CastTo` includes a specific generic overload just for non-null Nullable value-types, which is invoked in each of the following methods:

```cs
    int? nullInt = new Nullable<int>(5);

    var nullInt1 = nullInt.CastTo<int, float>();
    var nullInt2 = nullInt.CastTo(0.0);
    var nullInt3 = nullInt.CastTo(typeof(float));
    var nullInt4 = nullInt.CastTo("");

    // Converter: Nullable<int> --> float
    ConverterCollection.CurrentInstance.Add((int? a) =>
    {
        return (float)(a ?? 0);
    });
    var nullInt5 = new Nullable<int>(5).CastTo<int?, float>();
```
```

Be advised that in the following example invocation of the nullable extension method does not occur, due to the specific nature of generic declaration, not detailed further in here. 
You may need to resort to a `ConvertContext`. Consult the <a href="https://dotnet-cast-convert-transform.firebaseapp.com/" target="_blank">documentation</a> for details.

```cs
    int? nullInt = new Nullable<int>(10);

    var xy2 = nullInt.CastTo<int?, float>();
    var genericconv = nullInt.CastTo<Converter<int, float>>();

``` 

You can declare a custom NumberFormatter during adding, load serialized functions, and precede casting by a value-boxing step.

```cs

    ConverterCollection.CurrentInstance.Add<string, int>(
        s => int.Parse(s?.Trim(),  new NumberFormatInfo() { NumberGroupSeparator = ",", NumberDecimalDigits = 3 })
    );

    var stream = new FileStream(@"converters.dat", FileMode.Create);

    var dec = ((object)"6.5").CastTo<object, decimal>();
```

