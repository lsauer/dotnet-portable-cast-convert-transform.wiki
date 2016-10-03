
The converter collection instance is accessed through  `ConverterCollection.CurrentInstance`.  
The `ConverterCollection` is a static on-demand instanced _Singleton_ class containing all converters. The instance is:

- Indexed
- Disposable
- Enumerable
- Queryable via LINQ
- Easy Debugging
- Efficient

**Quick Pointers:**
 - Access anywhere via `ConverterCollection.CurrentInstance`. In case your instance is safe from disposal you may create a local reference. 
   - This should generally be case for any client desktop application.
 - Access the current number of converter instances in the Collection through `Count`. The count does not include any non-instanced converters attributed with 
  `LoadOndemand =  true`.
- Subscribe to `PropertyChange` Events such as `Count` via the static Singleton event invocator property `Singleton<ConverterCollection>.PropertyChanged` 
- Use `Initialize(...)` to scan and load any attributed converters from a class or assembly. Valid argument Types of the method overloads are:
    `Assembly`, `Assembly[]` , a `string` of the application's NameSpace, a class `Type` or any `IEnumerable<Type>`.
- Use `Add(...)` and `Add<,>(..)` to add new converters at runtime. Most strongly typed generic functions in the library have weakly typed counterparts.
- Use `Get(...)` and `Get<,>(..)` to lookup a converter. 
- Use `IConverterCollection` as a constructor argument to set any class up for converter *dependency injection*. Consult the examples for usage cases. 
