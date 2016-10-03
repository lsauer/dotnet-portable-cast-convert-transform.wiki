
Reading the sections thus far you are already familiarized with the syntax and possibilities of this library. 
Generally speaking best practices for using this library and conversion logic at large, breaks down to:

- Prefer strong typed method invocations, containers, etc...
- Prefer library methods that best describes the underlying type change relationship i.e. how similar are the intput/output types
- Prefer readability over complexity
- Prefer separation for conversion logic: separate files, classes, structs, exceptions and interfaces
- Prefer simplicity: i.e. complex converters made out of smaller ones
- Prefer declaring converters through attributes
- Prefer adding converters early and apply On-Demand-Load if converter use is not guaranteed instead
- Prefer passing a model with custom parameters rather than obtaining a `ConvertContext`
