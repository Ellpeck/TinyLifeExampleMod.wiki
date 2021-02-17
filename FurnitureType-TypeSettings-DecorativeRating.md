#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType').[FurnitureType.TypeSettings](./FurnitureType-TypeSettings.md 'TinyLife.Objects.FurnitureType.TypeSettings')
## FurnitureType.TypeSettings.DecorativeRating Field
A function that returns an integer for a given [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') instance of this type.  
The integer represents the decoration (or prettiness) rating of the object. The rating determines [EmotionModifier](./EmotionModifier.md 'TinyLife.Emotions.EmotionModifier') values like [TinyLife.Emotions.EmotionModifier.UglySurroundings](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionModifier.UglySurroundings 'TinyLife.Emotions.EmotionModifier.UglySurroundings').  
A negative return value makes the object be perceived as ugly, whereas a positive rating makes the object be perceived as pretty.  
By default, this function returns 0.  
```csharp
public Func<Furniture,int> DecorativeRating;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
