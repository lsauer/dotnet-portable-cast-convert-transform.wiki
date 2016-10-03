
Following in brief are graphs and short descriptions of important classes of the project. 
Detailed descriptions are provided in full in the <a href="https://dotnet-cast-convert-transform.firebaseapp.com/" target="_blank">documentation</a>.

### Exceptions

<img src="https://dotnet-cast-convert-transform.firebaseapp.com/inherit_graph_15.png">    


### Attributes

The library uses two custom attributes. `ConverterAttribute` ascribable to a `class` and 
`ConverterMethodAttribute` ascribable to a `delegate`. The attributes must be nested in just this order.

<img src="https://dotnet-cast-convert-transform.firebaseapp.com/inherit_graph_7.png">    



### The converter

Underlying the converters are a strongly typed container, declaring three types. `TIn`, `TOut`, `TArg`, with `TArg` 
being optionally used and set to `object` as a default value.

<img src="https://dotnet-cast-convert-transform.firebaseapp.com/inherit_graph_14.png" >    

