
In analogy to the Try convention of the .NET framework, TryCast may be more appropriate for casting, 
which suppresses any exceptions during the casting process and returns a boolean success value instead, whilst passing the casting result by reference.

Following are two examples:

```cs
    int result = default(int);
    if(5f.TryCast<float, int>(out result) == true)
    {
        // ... process result
    }

    decimal resultDecimal;
    if("400.01M".TryCast(out resultDecimal, 0.000001M) == true)
    {
        // ... process result
    }
```