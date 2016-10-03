
By invoking `AddStart(...)` on the `ConverterCollection` instance, a set of related converters can be added in a deferred manner,
such that a set of converters share specific `ConverterColllectionSettings`, and a mutual reference to a 
<a href="http://goo.gl/CPbouh" target="_blank">`CancellationToken`</a> for multi-threaded situations, as well as other parameters.   

As the method is deferred, the operation does not complete until the method `End()` is invoked, as shown in the following example:

```cs
    public class Program 
    {
        static void Main(string[] args)
        {
            ...
            // Add a set of releated converter delegates, explicitly setting `Program` as the BaseType. 
            CancellationTokenSource cancellationToken = new CancellationTokenSource();

            cc.AddStart<Program>(new ConverterCollectionSettings { UseFunctionDefaultWrapper = false, },
                                cancellationToken: cancellationToken.Token)
               .Add<string, bool>(s => s.ToLowerInvariant() == "true" ? true : false)
               .Add<string, byte[]>(s => System.Text.ASCIIEncoding.ASCII.GetBytes(s))
               //.Add<>()
            .End();
            ...
        }
    }
```