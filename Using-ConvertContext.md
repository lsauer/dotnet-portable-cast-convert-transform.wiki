
On rare occasions, a contextual data structure may be required which provides meta-data about the converting-process. Such data is provided by the `ConvertContext`,
and passed to the Convert function in question, when the parameter `withContext` of `ConvertTo` or `TryConvert` is set to `true`:

```cs
    ConverterCollection.CurrentInstance.Add( (bool b, object defval) => b.ToString() + defval)
    Console.WriteLine(true.ConvertTo<string>(1337, withContext: true));
``` 

This will pass a `ConvertContext` instance to the converter similar to the following:

```cs
{Core.TypeCast.Base.ConvertContext<object, string>}
    Argument: {Name = "Int32" FullName = "System.Int32"}
    Caller: "TryConvert"
    Converter: Converter`3[(Boolean, Object) => String] BaseType: StringToImage, 
                Attribute: [LoD:False,Base:StringToImage,DepInj:True,NamSp:System,Name:]
    From: {Name = "Object" FullName = "System.Object"}
    Method: null
    MethodInfo: null
    Nullable: false
    ThrowExceptions: true
    To: {Name = "String" FullName = "System.String"}
    Value: 1337
```

_Note: `Argument` is set to `null`, which is the `default`  if the type is `object` (Boxed)_

In that case the model-value that is passed to the converter function upon invocation will be wrapped in a `ConvertContext` instance, which implements `IConvertContext`.
The field-names follow the names of the arguments of the extension methods in the class `ObjectExtension`.

```cs
    public interface IConvertContext
    {
        Type From { get;  }
        Type To { get; }
        Type Argument { get; }
        object Value { get; }
        Converter Converter { get; }
        string Caller { get; }
        bool? Nullable { get; }
        bool? ThrowExceptions { get; }
        object Method { get; }
        MethodInfo MethodInfo{ get; }
    }
```

**Important:** The requirement for the converter function that can be invoked through `ConvertTo` is that the second argument must be of type `object`, as follows: 

```cs
    [ConverterMethod]
    public string Bool2StringWithOptInConvertContext(bool self, object model)
    {
        var context = model as IConvertContext;
        if(context != null) {
            var nullable = model.Nullable;
            // ... do something contextual ...
        }
        return self > 0 ? "true" : "false";
    }
```

_Note: To simply get the Converter instance within the converting function, prefer using `ConverterCollection.CurrentInstance.Get(...)` over obtaining an `IConvertContext` instance_.

In case the converter function should always be invoked by `ConvertTo(...withContext: true )` or `TryConvert(...withContext: true )` 
you are advised to set the Type of the second function argument as `IConvertContext`. Thus ensuring that an exception is thrown if the converter is not called with a context
and avoiding type boxing / casts.

Otherwise a `System.InvalidCastException` exception will be thrown.


_Note: The decision for implementing a converting-context as an opt-in rather, than inherently into the architecture of the `Converter` base-classes, 
is separation from invocation time arguments for thread-safety, along with avoidance of additional overhead for a feature rarely required.__

