#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan) Method
Adds the given [EmotionModifier](./EmotionModifier.md 'TinyLife.Emotions.EmotionModifier') with the given intensity and time  
```csharp
public bool AddEmotion(TinyLife.Emotions.EmotionModifier type, int amount, System.TimeSpan time);
```
#### Parameters
<a name='TinyLife-Objects-Person-AddEmotion(TinyLife-Emotions-EmotionModifier_int_System-TimeSpan)-type'></a>
`type` [EmotionModifier](./EmotionModifier.md 'TinyLife.Emotions.EmotionModifier')  
The type of emotion to add  
  
<a name='TinyLife-Objects-Person-AddEmotion(TinyLife-Emotions-EmotionModifier_int_System-TimeSpan)-amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The intensity of the emotion to add  
  
<a name='TinyLife-Objects-Person-AddEmotion(TinyLife-Emotions-EmotionModifier_int_System-TimeSpan)-time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of in-game time the emotion should last for  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be added or it was already applied  
