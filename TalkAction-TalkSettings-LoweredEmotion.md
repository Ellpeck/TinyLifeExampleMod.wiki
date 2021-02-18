#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](TalkAction-TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.LoweredEmotion Field
An [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that is lowered when this action is successful for both conversation partners.  
This uses [LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)](Person-LowerEmotion(EmotionType_float_GameSpeed) 'TinyLife.Objects.Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)') internally.  
Note that this value only has an effect if [LoweredEmotionAmount](TalkAction-TalkSettings-LoweredEmotionAmount 'TinyLife.Actions.TalkAction.TalkSettings.LoweredEmotionAmount') is greater than 0.  
```csharp
public EmotionType LoweredEmotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
