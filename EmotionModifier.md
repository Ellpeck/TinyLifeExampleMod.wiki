#### [Tiny Life](Home 'Home')
### [TinyLife.Emotions](TinyLife-Emotions 'TinyLife.Emotions')
## EmotionModifier Class
An emotion modifier stores information about a [Person](Person 'TinyLife.Objects.Person')'s current or past actions or events that influenced their [Emotion](Person-Emotion 'TinyLife.Objects.Person.Emotion') in some way.  
Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](EmotionModifier-Instance-Amount 'TinyLife.Emotions.EmotionModifier.Instance.Amount') determines the person's [Emotion](Person-Emotion 'TinyLife.Objects.Person.Emotion').  
Emotion modifiers can be applied automatically using [Condition](EmotionModifier-Condition 'TinyLife.Emotions.EmotionModifier.Condition') or manually using [AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)](Person-AddEmotion(EmotionModifier_int_TimeSpan) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)').  
```csharp
public class EmotionModifier
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EmotionModifier  
### Constructors
- [EmotionModifier(string, MLEM.Textures.TextureRegion, TinyLife.Emotions.EmotionType, System.Func&lt;TinyLife.Objects.Person,int&gt;)](EmotionModifier-EmotionModifier(string_TextureRegion_EmotionType_Func-Person_int-) 'TinyLife.Emotions.EmotionModifier.EmotionModifier(string, MLEM.Textures.TextureRegion, TinyLife.Emotions.EmotionType, System.Func&lt;TinyLife.Objects.Person,int&gt;)')
### Fields
- [Condition](EmotionModifier-Condition 'TinyLife.Emotions.EmotionModifier.Condition')
- [Emotion](EmotionModifier-Emotion 'TinyLife.Emotions.EmotionModifier.Emotion')
- [Icon](EmotionModifier-Icon 'TinyLife.Emotions.EmotionModifier.Icon')
- [Name](EmotionModifier-Name 'TinyLife.Emotions.EmotionModifier.Name')
- [Types](EmotionModifier-Types 'TinyLife.Emotions.EmotionModifier.Types')
### Methods
- [Register(TinyLife.Emotions.EmotionModifier)](EmotionModifier-Register(EmotionModifier) 'TinyLife.Emotions.EmotionModifier.Register(TinyLife.Emotions.EmotionModifier)')
