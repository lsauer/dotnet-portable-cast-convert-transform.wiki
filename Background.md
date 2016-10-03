
1. The .NET framework lacks a converter class that can be used flexibly for most applications, ranging from mobile to desktop and to servers. 
The implemented Converter functionality of `System.ComponentModel` is disliked among developers and overly complicated as is outlined in a code-excerpt
from MSDN for implementing a `System.String` to `System.Drawing.Point` converter:

```cs
    // example adapted from MSDN
    using System;
    using System.ComponentModel;
    using System.Globalization;
    using System.Drawing;

    public class PointConverter : TypeConverter {
       public override bool CanConvertFrom(ITypeDescriptorContext context, 
          Type sourceType) {
      
          if (sourceType == typeof(string)) {
             return true;
          }
          return base.CanConvertFrom(context, sourceType);
       }
       public override object ConvertFrom(ITypeDescriptorContext context, 
          CultureInfo culture, object value) {
          if (value is string) {
             string[] v = ((string)value).Split(new char[] {','});
             return new Point(int.Parse(v[0]), int.Parse(v[1]));
          }
          return base.ConvertFrom(context, culture, value);
       }
       public override object ConvertTo(ITypeDescriptorContext context, 
          CultureInfo culture, object value, Type destinationType) {  
          if (destinationType == typeof(string)) {
             return ((Point)value).X + "," + ((Point)value).Y;
          }
          return base.ConvertTo(context, culture, value, destinationType);
       }
    }
```

2. Additionally, `System.ComponentModel.TypeConverter` is absent in `Portable Class Libraries` (PCLs), with no immediate
portable alternative class filling in for the missing functionality.

3. By using this library in C# 6 parlance, the aforementioned example of a `String` to `Point` *Interconverter*, may be reduced to a few lines of code:

```cs
    using System.Drawing;

    ConverterCollection.CurrentInstance
                       .Add<string, Point>(s => string.IsNullOrWhiteSpace(s) 
                            ? default(Point)
                            : new Point(int.Parse(s?.Split(',').First()), int.Parse(s?.Split(',').Last()))
                       )
                       .Add<Point, string>(p => p?.X + "," + p?.Y);
```

The example above, may be written even more concise by adding an Interconverter pair at once:

```cs
    ConverterCollection.CurrentInstance.Add(
        (string s) => new Point(int.Parse(s?.Split(',').First()), int.Parse(s?.Split(',').Last())), 
                 p => $"{p?.X},{p?.Y}");

```

Indeed, writing this example comes with full IDE code-completion through strong type inference of the Integrated Developer Environment of choice, 
guiding the developer along the way. 
If required, culture and context information may be passed as a second function parameter, i.e. the model-argument, otherwise it can be safely omitted.

By the way, using the `C# Apply` library (See links), the example becomes even shorter, yet remains comprehensible at a single glance:
```cs 
    ConverterCollection.CurrentInstance
    .Add((string s) => s.Split(',').ApplyTo<Point>(int.Parse), p => $"{p?.X},{p?.Y}");
```

Concluding, this **library** attempts to bridge the gap, with a **portable, well developed, documented and tested converter base**.  

_Note: Assuming that for a high performance loop scenario, carefully in-lined code exceeds the benefit of any additional function invocations, 
this library is widely and generally applicable.__
