
In Addition to the LINQ functions provided by the framework or additional packages, the library provides the following filters

* **List of LINQ filters:**
    *   `WithFrom(TypeInfo typeFrom)`
    *   `WithTo(TypeInfo typeTo)`
    *   `WithArgument(TypeInfo typeArgument)`
    *   `WithBaseType(TypeInfo typeBase)`
    *   `WithStandard(bool? isStandard)`
    *   `WithDefaultFunction(bool? hasDefaultFunction)`
    *   `WithFromIsGenericType(bool? typeFromIsGenericType)`
    *   `WithToIsGenericType(bool? typeToIsGenericType)`
    *   `WithFunctionName(string functionName)`
    *   `WithConverterAttributeName(string attributeName)`

Be advised that all `Get` functions are a Facade, which at its core wrap these aforementioned Query filters. These filter functions reside in the static class `ConverterCollectionFilters`.  
The Query function `ApplyAllFilters(typeTo:..., typeArgument:..., )` in turn, wraps all LINQ Query filter functions serving as a a central hub, with the `arguments` and Types provided 
in the list above.

