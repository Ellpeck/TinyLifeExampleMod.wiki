# [EmotionModifier](./EmotionModifier.md)

Namespace: [TinyLife]() > [Emotions]()

Assembly: Tiny Life.dll

## Summary
An emotion modifier stores information about a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)'s current or past actions or events that influenced their [Emotion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) in some way.  Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md) determines the person's [Emotion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md).  Emotion modifiers can be applied automatically using [Condition](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) or manually using [TimeSpan)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/AddEmotion(TinyLife/Emotions/EmotionModifier,System/Int32,System/TimeSpan).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| EmotionModifier ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`TextureRegion`](./EmotionModifier.md), [`EmotionType`](./EmotionType.md), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2)\<[`Person`](./../Objects/Person.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)> ) | Creates a new emotion modifier with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Condition | An (optional) condition that has to be met for this emotion modifier to be applied to a person.  If this value is non-null, and the value returned by this function is greater than zero, this emotion modifier will be applied to a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) with the [Amount](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md) set to the return value.  If this value is not set, the emotion modifier has to be applied manually using [TimeSpan)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/AddEmotion(TinyLife/Emotions/EmotionModifier,System/Int32,System/TimeSpan).md). | 
| Emotion | The [EmotionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) that this emotion modifier causes (if the [Amount](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md) is high enough) | 
| Icon | This emotion modifier's icon which will be displayed in the emotions menu | 
| Name | This emotion modifier's name | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Asleep |  | 
| BadCreation |  | 
| BadFood |  | 
| BoringWork |  | 
| BrokenUpWith |  | 
| CaughtBeingInappropriate |  | 
| Demoted |  | 
| DirtyConversationPartner |  | 
| DirtyDishes |  | 
| FailedJoke |  | 
| FailedRomance |  | 
| FinishedMod |  | 
| Fired |  | 
| FriendDied |  | 
| FunFoolingAround |  | 
| GoodFood |  | 
| HackingFail |  | 
| Jobless |  | 
| LovelyInteraction |  | 
| MeanConversationPartner |  | 
| NeedsToilet |  | 
| NegativeGauge |  | 
| NicelyDecorated |  | 
| NoPromotion |  | 
| NotEnoughCreative |  | 
| PassedOut |  | 
| PeedSelf |  | 
| PerfectCreation |  | 
| PleasantInteraction |  | 
| PositiveGauge |  | 
| Promoted |  | 
| ReadBook |  | 
| RepairFail |  | 
| SawSomethingPersonal |  | 
| SleptOutside |  | 
| StartedDating |  | 
| Types | A registry that contains all [EmotionModifier](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) instances from the game and mods | 
| UglySurroundings |  | 
| VeryBored |  | 
| VeryDirty |  | 
| VeryHungry |  | 
| VeryLonely |  | 
| VeryTired |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`EmotionModifier`](./EmotionModifier.md) ) | Registers the given emotion type into the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) registry | 


