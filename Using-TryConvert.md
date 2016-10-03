

In analogy to the _Try_ convention of the .NET framework, TryConvert may be more appropriate for converting, 
which suppresses any exceptions during the converting process and returns a boolean success value instead, whilst passing the conversion result by reference.

Following is an example, using the converter function from the example provided in the preceding section:

```cs
    Size outsize;
    bool successSize = new Point(2, 4).TryConvert<Size>(out outsize, new Rectangle(1, 2, 3, 4));
    if(successSize == true)
    {
        //... process result
    }
```

#### Model arguments and events

Provided below is a code example for a more involved and comprehensive converter example which take a `String` and converts it into a `MemoryStream` of an _Image_.  
The code is provided in full in the examples folder of the library.
For brevity's sake the `EventModelBase` is excluded from being listed herein.

Following, the _"model"_ class is declared, with a simplified inheritance model, along with events required. 

```cs 
    public class TextModel : EventModelBase, IModel
    {
        public Font Font { get; set; }
        public Brush Brush{ get; set; }
        public Point Point{ get; set; }
        public Size Size{ get; set; }
        public Color TextColor { get; set; }
        public Color CanvasColor { get; set; }

        public bool LeftToRight { get; set; } = true;
    }

    var textModel = new TextModel()
    {
        Size = new Size(400, 50),
        Font = new Font("Arial", 12),
        Brush = Brushes.Black,
        Point = new Point(40, 20),
    };

    textModel.StatusChanged += (object sender, EventModelBase.Status e) =>
    {
        Console.WriteLine($"{sender.GetType().Name} ....{e.ToString()}");
    };
```

Next, the actual converter logic is implemented and added. Please note that the example is written such as to purposefully demonstrate features of the library.

In an actual project, be advised to put a converter of this complexity in a separate class and split it up into several smaller converter-units, 
pragmatically adhering to the Single Responsibility Principle.

```cs
    ConverterCollection.CurrentInstance.Add(
        (int[] a, string b) => new MemoryStream(Encoding.ASCII.GetBytes(a.ToString() + b.ToString()))
    );
    new[] { 1, 3, 4, 5 }.ConvertTo<MemoryStream>("");

    // A more complex converter example: convert a string to text taking a Data-Model Object as second argument. 
    // The model encapsulates in a strict, declarative manner any further arguments
    // The parameter of the function may even be an interface!
    Func<string, IModel, MemoryStream> stringToPngImage = (text, dto) =>
        {
            var model = dto as TextModel;
            if (model == null)
            {
                return null;
            }
            model.OnStatusChanged(EventModelBase.Status.Started);
            Image image = new Bitmap(model.Size.Width, model.Size.Height);
            Graphics graphics = Graphics.FromImage(image);
            model.OnStatusChanged(EventModelBase.Status.Busy);
            graphics.DrawString(text, model.Font, model.Brush, model.Point);
            graphics.Dispose();
            var imageStream = new MemoryStream();
            image.Save(imageStream, ImageFormat.Png);
            image.Dispose();
            model.OnStatusChanged(EventModelBase.Status.Completed);
            return imageStream;
        };
    // creates a strictly typed Converter instance: Converter<string, MemoryStream, IModel> and adds it to the static, thread-safe collection
    ConverterCollection.CurrentInstance.Add(stringToPngImage);

    var streamPng = $"Draw Some variable Text with {nameof(stringToPngImage)}".ConvertTo<MemoryStream>(textModel);
    System.IO.File.WriteAllBytes(@"testpng.png", streamPng.ToArray());
```

