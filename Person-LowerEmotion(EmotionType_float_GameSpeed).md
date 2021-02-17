#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed) Method
Lowers any [EmotionModifiers](./Person-EmotionModifiers.md 'TinyLife.Objects.Person.EmotionModifiers') of the given [EmotionType](./EmotionType.md 'TinyLife.Emotions.EmotionType') by the given percentage.  
Each modifier's [Time](./EmotionModifier-Instance-Time.md 'TinyLife.Emotions.EmotionModifier.Instance.Time') will be lowered by the percentage of their [TotalTime](./EmotionModifier-Instance-TotalTime.md 'TinyLife.Emotions.EmotionModifier.Instance.TotalTime').  
```csharp
public bool LowerEmotion(TinyLife.Emotions.EmotionType type, float percentage, TinyLife.GameSpeed speed=TinyLife.GameSpeed.Regular);
```
#### Parameters
<a name='TinyLife-Objects-Person-LowerEmotion(TinyLife-Emotions-EmotionType_float_TinyLife-GameSpeed)-type'></a>
`type` [EmotionType](./EmotionType.md 'TinyLife.Emotions.EmotionType')  
The type of emotion to lower  
  
<a name='TinyLife-Objects-Person-LowerEmotion(TinyLife-Emotions-EmotionType_float_TinyLife-GameSpeed)-percentage'></a>
`percentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The percentage to lower the emotion by  
  
<a name='TinyLife-Objects-Person-LowerEmotion(TinyLife-Emotions-EmotionType_float_TinyLife-GameSpeed)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The game's current speed, or [Regular](./GameSpeed.md#GameSpeed-Regular 'TinyLife.GameSpeed.Regular') by default  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be lowered, or this person had no emotion modifiers of the given type  
