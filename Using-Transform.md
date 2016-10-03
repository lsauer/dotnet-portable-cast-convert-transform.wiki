
Transform is useful in situations wherein the input and output type are similar or the same. Aside from linguistics the implementation is similar.
All Types involved in the conversion must be from the same namespace.

If the optional parameter `strictTypeCheck` is set to `true`, an exception will be thrown if the input and output types do not match.
This does not hold true for the Try version, which has no optional `strictTypeCheck` argument.


In the following example, a converter transposing a 2x2 Square matrix is implemented. Aptly, `Transform` is invoked as the output and input types match.

Transformations are different from `Convert` and `Cast` operations in that there can be disambiguate functions, all of which operate on the same input-, 
output- and model parameter types, yet may yield completely different values.

As such, converters should be assigned by named aliases or delegates. Follow best-practices by using a transform enumerable. 
However a string argument may be passed as alias as well.

Additionally, best-practices recommend that an assertively named delegate is declared, as explicatively shown in the following code sample:

