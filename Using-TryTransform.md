

In analogy to the _"Try"_ convention of the .NET framework, `TryTransform` may be more appropriate for transformations, 
which suppresses any exceptions during the transforming process and returns a boolean success value instead, whilst passing the transformation result by reference.

Following is an example, using the transformation function from the example provided in the preceding section:

```cs
    float matrix2x2Det;
    if(matrix.TryTransform(out matrix2x2Det) == true)
    {
        //... perform further steps on result
    }

    float matrix2x2Det2;
    if(matrix.TryTransform<Transpose1xN, float>(out matrix2x2Det2) == true)
    {
        //... perform further steps on result
    }


```