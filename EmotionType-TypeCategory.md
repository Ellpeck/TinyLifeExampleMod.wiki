#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Emotions](./TinyLife-Emotions.md 'TinyLife.Emotions').[EmotionType](./EmotionType.md 'TinyLife.Emotions.EmotionType')
## EmotionType.TypeCategory Enum
An enumeration used for [Category](./EmotionType-Category.md 'TinyLife.Emotions.EmotionType.Category') that represents a general category an emotion can fit into.  
The values are ordered in a way such that, if two emotion amounts sum to the same value, the one with the lower category will be chosen.  
```csharp
public enum EmotionType.TypeCategory
```
### Fields
<a name='EmotionType-TypeCategory-Negative'></a>
`Negative` 0  
A negative emotion, like [TinyLife.Emotions.EmotionType.Sad](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Sad 'TinyLife.Emotions.EmotionType.Sad') or [TinyLife.Emotions.EmotionType.Embarrassed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Embarrassed 'TinyLife.Emotions.EmotionType.Embarrassed')  
  
<a name='EmotionType-TypeCategory-Positive'></a>
`Positive` 1  
A positive emotion, like [TinyLife.Emotions.EmotionType.Happy](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Happy 'TinyLife.Emotions.EmotionType.Happy')  
  
<a name='EmotionType-TypeCategory-Neutral'></a>
`Neutral` 2  
A neutral emotion, like [TinyLife.Emotions.EmotionType.Fine](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Fine 'TinyLife.Emotions.EmotionType.Fine') or [TinyLife.Emotions.EmotionType.Asleep](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Asleep 'TinyLife.Emotions.EmotionType.Asleep')  
  
