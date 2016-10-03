
Provided below is an abbreviated example of what code may look like in your project: 

```cs
    using System.Runtime.CompilerServices;
    // IPolyNucleotide.cs
    public interface IPolyNucleotide { ... }

    // used for "Tranform-Aliasing"
    delegate DNA Complimentary(string dnaSequence, AModelClass arguments);

    // DNA.cs
    [Converter]
    public class DNA : IPolyNucleotide
    {
        [ConverterMethod]
        protected IProtein ToProtein(string dnaSequence, bool homologyLookup = false)
        {
            ... ...
        }

        [ConverterMethod]
        [MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static DNA Complimentary(string dnaSequence, AModelClass arguments)
        {
            ... ...
        }
        ...
    }
```
