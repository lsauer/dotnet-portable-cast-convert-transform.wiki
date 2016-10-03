
Many intuitive and concise ways of adding converters to the `ConverterCollection` exists and will be provided in brief in the subsequent listings. 
Be advised that by design Converters cannot be removed, other than through the methods provided by the `BlockingCollection` using `ConsumingEnumerator`.

Following are the most common ways of adding converters at runtime:

- Through *Initialize*
    
        ConverterCollection.CurrentInstance.Initialize(Assembly assembly);
        ConverterCollection.CurrentInstance.Initialize(Type className);
        ...

- As an Interconverter pair:

       ConverterCollection.CurrentInstance.Add(
            (string s) => new Point(int.Parse(s?.Split(',').First()), int.Parse(s?.Split(',').Last())), 
            p => $"{p.X},{p.Y}"
       );

- As an Transformer associated by a delegate:

        delegate double Entropy(byte[] data, EntropySettings model);
        ConverterCollection.CurrentInstance.Add<byte[], EntropySettings, double, Entropy>((da, se) => {
            ...
        });

- As a a boxed delegate (`object`)

        var fileStream = new FileStream(@"converters.dat", FileMode.Open);
        var binaryFormatter = new BinaryFormatter();
        var func = binaryFormatter.Deserialize(fileStream );
        ConverterCollection.CurrentInstance.Add(func);

- As a (lambda) function
 
        ConverterCollection.CurrentInstance.Add((Point[] pts) => new Perimeter(pts));

       //with generics
       ConverterCollection.CurrentInstance.Add((Point a, someGenericClass<Point, ConverterAttribute> b) =>
       {
           return new someGenericClass<Point, ConverterAttribute>();
       });

- With an explicit baseType

        public class ShapeMath { .... }
        ConverterCollection.CurrentInstance.Add<Point[], Perimeter, ShapeMath>((Point[] pts) => new Perimeter(pts));

- With Constructor Dependency Injection

        [Converter (dependencyInjection: true)]
        public class ConverterDefaults
        {
           public ConverterDefaults(IConverterCollection collection) : base(collection)
           {
                this.NumberFormat = ConverterCollectionSettings.DefaultNumberFormat.Clone() as NumberFormatInfo;
                collection.Add<object, int>(o => int.Parse(o?.ToString() ?? string.Empty, this.NumberFormat), this.GetType())
            }
        }
        
