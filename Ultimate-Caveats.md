
- When using the serialization and deserialization in a productive setting, please ensure that you are using a virtualized, sandboxed environment such as 
<a href="https://en.wikipedia.org/wiki/Docker_(software)" target="_blank">Docker</a> or are executing the assemblies in a trusted environment. 
Furthermore ensure that the C# languages match for version and bytecode compatibility between the serializing and the deserializing platform.

- The thread-safety pertains to the internal handling of the converter collection, not the custom implementation of converter user-logic.
Implementers are not freed from the responsibility of thread-safety in multi-threaded applications. Simply adding a custom converter logic to the ConverterCollection
does not automatically confer immunity of common threading issues.
