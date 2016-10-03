
By knowing the terminology and applying each library function appropriately to a given context, 
your code is more readable, entails better IDE code introspection and ultimately is more maintainable.   

For instance, if a peer narrowed down a bug to a major underlying type change, then a subsequent investigation can yield the corresponding code units faster.

 - **Casting [Type]** - a process that changes a value from one data type to another.
 - **Converting** - a process that changes the form, character, or function of something.
 - **Transforming** a process that changes a figure, expression, or function into another one of similar value.

 Following is a table listing the gravity of the type-change, the types involved and the corresponding library functions.   
 The library extends `object` with static extension methods. There are many method overloads making the invocations fit a given context 
 and individual coding style.


Type Change  |      Function Types        | Function           | _"Try"_-Function     | Overloads
------------ |--------------------------- | :----------------: | :------------------: | -----------
`[ ~  ]`    | `(TIn, [TIn2]) => TOut`  | `Transform`       | `TryTransform`      |  Weak, Optional model and _"Add"_ function
`[ ~  ]`    | `(TIn, [TIn2]) => TOut`  |`Transform<,>`     | `TryTransform<,>`   |  Strict, Optional model and _"Add"_ function
`[ +~ ]`    | `(TIn, [TOut]) => TOut`  |`CastTo`           | `TryCast`            |  Weak, Optional default-value
`[ +~ ]`    | `(TIn, [TOut]) => TOut`  |`CastTo<,>`        | `TryCast<,>`        |  Strict, Optional default-value
`[ ++ ]`    | `(TIn, [TArg]) => TOut`  |`ConvertTo`        | `TryConvert`        |  Weak, Optional model-value
`[ ++ ]`    | `(TIn, [TArg]) => TOut`  |`ConvertTo<,>`     | `TryConvert<,>`     |  Strict, Optional model-value

 
The `Try...` functions adhere to the _"Try"_ convention of .NET, returning a boolean value of `false` or `true` upon success or failure, 
whilst passing the result value as a reference via `out`.

Take a look at the <a href="https://dotnet-cast-convert-transform.firebaseapp.com/" target="_blank">documentation</a> 
or a glance at the section <a href="https://csharpguidelines.codeplex.com/" target="_blank">best practices</a>. 
