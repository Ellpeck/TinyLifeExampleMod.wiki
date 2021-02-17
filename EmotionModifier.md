#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Emotions](./TinyLife-Emotions.md 'TinyLife.Emotions')
## EmotionModifier Class
An emotion modifier stores information about a [Person](./Person.md 'TinyLife.Objects.Person')'s current or past actions or events that influenced their [Emotion](./Person-Emotion.md 'TinyLife.Objects.Person.Emotion') in some way.  
Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](./EmotionModifier-Instance-Amount.md 'TinyLife.Emotions.EmotionModifier.Instance.Amount') determines the person's [Emotion](./Person-Emotion.md 'TinyLife.Objects.Person.Emotion').  
Emotion modifiers can be applied automatically using [Condition](./EmotionModifier-Condition.md 'TinyLife.Emotions.EmotionModifier.Condition') or manually using [AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)](./Person-AddEmotion(EmotionModifier_int_TimeSpan).md 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)').  
```csharp
public class EmotionModifier
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EmotionModifier  
### Constructors
- [EmotionModifier(string, MLEM.Textures.TextureRegion, TinyLife.Emotions.EmotionType, System.Func&lt;TinyLife.Objects.Person,int&gt;)](./EmotionModifier-EmotionModifier(string_TextureRegion_EmotionType_Func-Person_int-).md 'TinyLife.Emotions.EmotionModifier.EmotionModifier(string, MLEM.Textures.TextureRegion, TinyLife.Emotions.EmotionType, System.Func&lt;TinyLife.Objects.Person,int&gt;)')
### Fields
- [Condition](./EmotionModifier-Condition.md 'TinyLife.Emotions.EmotionModifier.Condition')
- [Emotion](./EmotionModifier-Emotion.md 'TinyLife.Emotions.EmotionModifier.Emotion')
- [Icon](./EmotionModifier-Icon.md 'TinyLife.Emotions.EmotionModifier.Icon')
- [Name](./EmotionModifier-Name.md 'TinyLife.Emotions.EmotionModifier.Name')
- [Types](./EmotionModifier-Types.md 'TinyLife.Emotions.EmotionModifier.Types')
### Methods
- [Register(TinyLife.Emotions.EmotionModifier)](./EmotionModifier-Register(EmotionModifier).md 'TinyLife.Emotions.EmotionModifier.Register(TinyLife.Emotions.EmotionModifier)')
