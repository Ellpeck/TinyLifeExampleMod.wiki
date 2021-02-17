#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.EmotionModifiers Field
The [EmotionModifier.Instance](./EmotionModifier-Instance.md 'TinyLife.Emotions.EmotionModifier.Instance') objects that are currently applied to this person.  
To access this collection efficiently, use [AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)](./Person-AddEmotion(EmotionModifier_int_TimeSpan).md 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)'), [RemoveEmotion(TinyLife.Emotions.EmotionModifier)](./Person-RemoveEmotion(EmotionModifier).md 'TinyLife.Objects.Person.RemoveEmotion(TinyLife.Emotions.EmotionModifier)') and [LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)](./Person-LowerEmotion(EmotionType_float_GameSpeed).md 'TinyLife.Objects.Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)').  
```csharp
public readonly List<Instance> EmotionModifiers;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[EmotionModifier.Instance](./EmotionModifier-Instance.md 'TinyLife.Emotions.EmotionModifier.Instance')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
