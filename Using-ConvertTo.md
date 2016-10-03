

The convert methods `ConvertTo` and `TryConvert`, can involve up to three different types, to convert an arbitrary input type to another arbitrary output type,
using an optional second _model_ argument, which encapsulates all data required for the custom conversion function.

- Use _Convert_ whenever an unrestricted Type A is to be changed into an unrestricted Type B, with an implied convertible relationship 
    between the two and / or a complexity that requires additional arguments.   
- Use _TryConvert_ to prevent raising exceptions during the invocation of the custom _conversion-logic_.



Following is an example absent of accompanying notes:

```cs
    Func<Point, Rectangle, Size> delegateThreeTypes = (ap, br) =>
        {
            var rect2 = (Rectangle)br;
            if(ap.X * ap.Y > rect2.X * rect2.Y)
            {
                return new Size(ap.X, ap.Y);
            }
            return new Size(rect2.X, rect2.Y);
        };

    Point somePoint = new Point(1, 2);
    Size size = somePoint.ConvertTo<Point, Size>(new Rectangle(1, 1, 2, 2));

```
