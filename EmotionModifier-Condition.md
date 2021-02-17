#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Emotions](./TinyLife-Emotions.md 'TinyLife.Emotions').[EmotionModifier](./EmotionModifier.md 'TinyLife.Emotions.EmotionModifier')
## EmotionModifier.Condition Field
An (optional) condition that has to be met for this emotion modifier to be applied to a person.  
If this value is non-null, and the value returned by this function is greater than zero, this emotion modifier will be applied to a [Person](./Person.md 'TinyLife.Objects.Person') with the [Amount](./EmotionModifier-Instance-Amount.md 'TinyLife.Emotions.EmotionModifier.Instance.Amount') set to the return value.  
If this value is not set, the emotion modifier has to be applied manually using [AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)](./Person-AddEmotion(EmotionModifier_int_TimeSpan).md 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)').  
```csharp
public readonly Func<Person,int> Condition;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
