
#### &nbsp;&nbsp; 1. *Install* with the <a href="http://goo.gl/iekUWH" target="_blank">NuGet Package manager</a>: 
    
```sh
        PM> Install-Package Core.Cast-Transform-Convert
```  

#### &nbsp;&nbsp; 2. *Add the namespace* to your top-listed using directives: 

```cs
        using Core.TypeCast;
```

#### &nbsp;&nbsp; 3. *Create a class* with one or more methods: 

```cs
        using Core.TypeCast;

        class MyConverter 
        {
            ...
        }
```

#### &nbsp;&nbsp; 4. *Attribute* any class: 

```cs
        using Core.TypeCast;

        [Converter]
        class MyConverter 
        {
            ... 
        }
```    
######  &nbsp;&nbsp;&nbsp; Subsequently, attribute the methods:

```cs
        using Core.TypeCast;

        [Converter]
        class MyConverter 
        {
            [ConverterMethod]
            public int MyIntConverterMethod(string argument) 
            { 
                ... ... ... 
            } 
        }
```
#### &nbsp;&nbsp; 5. **Done!** 

Now, invoke conversions in your code anywhere as follows: 
```cs
    var castedInt = "500s".CastTo<int>();
    var protein = "GAGTGCGCCCTCCCCGCACATGCGCCCTGACAGCCCAACAATGGCGGCGCCCGCGGAGTC".ConvertTo<IProtein>();
```
Use library functions which suit the change of type descriptively:

    `var complimentary = "GAGTGCGCCCTCCCCGCACATGCGCCCTGACAGCCCAACAATGGCGGCGCCCGCGGAGTC".Transform<Complementary>();`

