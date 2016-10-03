
Find below an example to provide a glimpse of what the code will look like in a practical example of converting a string to an image:

```cs
    
    using Core.TypeCast;
    
    [Converter(loadOnDemand: true, nameSpace: nameof(System), dependencyInjection: true)]
    public class StringToImage
    {
        [ConverterMethod]
        public override Image Convert(string valueTyped, Image defaultValueTyped = null)
        {
             
            var font = new Font(FontFamily.GenericSerif, 12);
            Image img = new Bitmap(400, 100);
            Graphics drawing = Graphics.FromImage(defaultValueTyped ?? img);
            SizeF textSize = drawing.MeasureString(valueTyped, font, 400);
           
            StringFormat sf = new StringFormat();
            sf.Trimming = StringTrimming.Word;
            drawing.Clear(Color.Transparent);
           
            Brush textBrush = new SolidBrush(Color.Black);
            drawing.DrawString(valueTyped, font, textBrush, new RectangleF(0, 0, textSize.Width, textSize.Height), sf);

            textBrush.Dispose();
            drawing.Dispose();
            return img;
        }
    }
```

Which would then be used in productive code as follows:

```cs
    var fileName = @"~/mydir/textout.png";
    var imagePng = $"Some variable Text {nameof(Program.StringToImage)}".ConvertTo<Image>();
    imagePng.Save(fileName);
```

**Another example**, excerpted from *Example 11*:

```cs
    public delegate string ConsensusSequence(Protein protein);

    [Converter]
    public class PolyNucleotideSequence : SequenceBase
    {
        ...
        [ConverterMethod(passInstance: true, BaseType = typeof(DNA.ConsensusSequence))]
        public string ToConsensus()
        {
            var list = this.ToCodonCandidates();
            ....
            return list.ToString().ToUpperInvariant();
        }
        ...
```

In the example above, the argument-less method needs to wrapped in order to take an instance of the class as first argument and invoked the method through an instance.
This is archived explicitly by declaring the argument `passInstance = true`. Moreover the method is *aliased* to a delegate  
`DNA.ConsensusSequencce` to be invoked through Transform as follows

```cs 
        var orfs = dnaSeq.FindORFs(minLength: 15, maxLength: 150);
        var seq = orfs.FirstOrDefault().CastTo<Protein>().Transform<ConsensusSequence, string>();
```

Or alternatively invoking Transform weakly-typed:
```cs 

        var orfs = dnaSeq.FindORFs(minLength: 15, maxLength: 150);
        var seq = orfs.FirstOrDefault().CastTo<Protein>().Transform<ConsensusSequence>();
```

## Using the library

Outlined in the following sections are examples of how to use the various library extension methods.  
Subsequently you may peek ahead at the [best practice](#best-practices) paragraph.

In addition, any Integrated Development Environment (IDE) aided with code Introspection such as [_Sharpdevelop_](http://www.icsharpcode.net/), 
[_Xamarin Studio_](https://www.xamarin.com/studio) or [_KDevelop_](https://www.kdevelop.org/), will let you discover other available method overloads 
in-tune with your individual code style.

Once the library has been added to your packages.list, you will have a lazy-instancing Singleton class of Type `ConverterCollection`.
The `ConverterCollection` is based on the library dependency <a href="https://www.nuget.org/packages/CSharp.Portable-Singleton/" target="_blank">`Portable-Singleton`</a>,
and support full access to `IQueryable` and `IEnumerable`, in addition to being disposable - a key aspect for supporting server Environments.

Following is an inheritance-graph of the aforementioned relations:

<img src="https://dotnet-cast-convert-transform.firebaseapp.com/inherit_graph_8.png" >    
