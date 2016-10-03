
Any custom written converter logic is brought into the context of a strong-type generic converter container instance, with the abstract base-class `Converter`.
In general converters are instanced internally by a Factory during the process of adding custom-converters to the static collection `ConverterCollection` by various means.  
The easiest way of adding converters is by attributing methods throughout the assembly, through the attributes `ConverterAttribute` and `ConverterMethodAttribute`, 
in just this nesting order.
