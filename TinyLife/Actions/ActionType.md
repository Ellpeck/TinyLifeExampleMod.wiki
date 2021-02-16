# [ActionType](./ActionType.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

## Summary
Action types are blueprints for [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) instances which can be registered using [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/Register(TinyLife/Actions/ActionType/TypeSettings).md).  An action type contains information about its action and can create an instance using [Construct](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/TypeSettings.md).

## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Settings | The [TypeSettings](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/TypeSettings.md) for this action type, which actually contain this type's properties. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Construct ( [`ActionInfo`](./ActionInfo.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`ActionVariety`](./ActionVariety.md)> ) | Creates a new [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) instance of this [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md). | 
| GetDisplayName ( [`ActionInfo`](./ActionInfo.md) ) |  | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AskAboutDay |  | 
| AskToLeave |  | 
| BreakUp |  | 
| CallOver |  | 
| ChangeClothes |  | 
| Chat |  | 
| CleanDish |  | 
| ComplimentLooks |  | 
| ConfideIn |  | 
| CookFood |  | 
| Drive |  | 
| Eat |  | 
| Flirt |  | 
| FoolAround |  | 
| GaugeRelationship |  | 
| GetIngredients |  | 
| GetJob |  | 
| GoHere |  | 
| GoHome |  | 
| HackSomeone |  | 
| ImplyMotherIsCamel |  | 
| Insult |  | 
| MakeRisqueRemark |  | 
| ModGame |  | 
| MopPuddle |  | 
| Paint |  | 
| PassOut |  | 
| PeeSelf |  | 
| PickUp |  | 
| PlayGames |  | 
| PlayTrick |  | 
| PracticeJokes |  | 
| PracticeProgramming |  | 
| PracticeSpeech |  | 
| PrepareFood |  | 
| PutAwayBook |  | 
| PutDown |  | 
| QuitJob |  | 
| Read |  | 
| Repair |  | 
| SellPainting |  | 
| Sit |  | 
| SitToilet |  | 
| Sleep |  | 
| StartDating |  | 
| Starve |  | 
| TakeShower |  | 
| Talk |  | 
| TellComplexJoke |  | 
| TellEngagingStory |  | 
| TellFunnyStory |  | 
| TellJoke |  | 
| TellPeopleToLeaveRoom |  | 
| TellStory |  | 
| ThisIsInappropriate |  | 
| Types | A list of all available action types.  To register your own action types, use the [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/Register(TinyLife/Actions/ActionType/TypeSettings).md) method. | 
| VisitLot |  | 
| WakeUp |  | 
| Walk |  | 
| WatchTv |  | 
| Work |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanExecuteAll ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`CanExecuteDelegate`](./ActionType.md)[] ) |  | 
| CanPlaceHeldItem ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines whether or not the item that is currently held by the given person can be placed in an object spot on the given object. | 
| CanWorkAtComputer ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the action object (which is expected to be a computer) meets all of the criteria for working at it | 
| GetMatchingActions ( [`ObjectCategory`](./../Objects/ObjectCategory.md) ) | Returns a set of actions that match any the given [ObjectCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) flag values.  No check occurs that determines whether or not the action is valid in any given circumstance, other than the category. | 
| HasChair ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the given object is sat on a table or desk that has a chair. | 
| IsComfortable ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the person is comfortable enough to execute an action.  A comfortable person is one that doesn't have the [Uncomfortable](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) or [Sad](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) emotions. | 
| IsDislikedOrMean ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the action is executed manually, the given [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md)'s person has the [Mean](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md) personality type, or if the interaction partner has the [Disliked](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/RelationshipType.md) relationship type (or lower). | 
| IsEmptyHanded ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the person is not holding an item. | 
| IsFunctional ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method inteded to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the action object is functional or broken.  This method always returns [Valid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteResult.md) if the object is not breakable. | 
| IsHoldingOrPlaceableOn ( [`ActionInfo`](./ActionInfo.md), [`ObjectCategory`](./../Objects/ObjectCategory.md), [`Predicate`](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1)\<[`Furniture`](./../Objects/Furniture.md)> ) | A helper method to check whether or not the person in the given [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) is an item that matches the predicate (`isAllowed`) and the [GetActionObject--1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetActionObject--1.md) is of the required type (`goalParent`) or if the action object itself matches the predicate. | 
| IsNotEmbarrassed ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the person is [Embarrassed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) or not | 
| IsReadyForRomance ( [`ActionInfo`](./ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method intended to be used with [CanExecuteDelegate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteDelegate.md) that determines if the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) and their interaction partner are [Unrelated](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md) and whether the action is executed manually or their [RomanceLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) is higher than 0.  This method will also return [TooSad](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/CanExecuteResult.md) if the person is currently feeling [Sad](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md).  This method should be used for [SocialAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) actions that are romantic in nature. | 
| Register ( [`TypeSettings`](./ActionType.md) ) |  | 


