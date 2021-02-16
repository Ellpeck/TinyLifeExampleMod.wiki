# [Action](./Action.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Action.md)

## Summary
An action is something that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) does.  An action is always derived from an underlying [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that contains various action settings.  Actions can be queued up for a person ([ActionQueue](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)) or currently active ([CurrentActions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)).  To create a more complex action, it is best to extend [MultiAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/MultiAction.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Action ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) | Creates a new action from the given [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Info | The [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) for this action that contains the clicked (or otherwise targeted) objects and more | 
| Type | The [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that this action instance derives from | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ElapsedTime | The amount of in-game time that has elapsed since this action has started | 
| IsCurrent | Returns true if this action instance is currently active.  This is a shorthand for a [CurrentActions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) containment check. | 
| IsUnderlying | Stores whether this action is an underlying action of either a [MultiAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/MultiAction.md) or a [UnderlyingAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction.md) | 
| Map | The [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) that this action occurs on | 
| Person | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) that this action is being executed by | 
| StartedAutomatically | If this value is true, this action was started using [PersonAi](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/PersonAi.md) or through another action rather than by the player | 
| Variety | The [ActionVariety](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionVariety.md) that this action was initialized with.  If this is null, then the underlying [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) has no varieties. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanCancel ( [`Action`](./Action.md) ) | Returns whether or not this action can be canceled by the given outside source.  Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  By default, actions can only be canceled if the `cancelSource` is null. | 
| CanMultitask ( [`Action`](./Action.md) ) | Return true on this method if this action can be multi-tasked along with the passed [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md).  To actually check this property, [Action)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/CanMultitask(TinyLife/Actions/Action,TinyLife/Actions/Action).md) should be used as it compares both objects.  A multi-tasking is an action that [IsCurrent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) along with another action.  By default, multi-tasking is disallowed for any action. | 
| CausesExtremelyFastSpeed (  ) | Returns true if this action, while it [IsCurrent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md), should cause the [ExtremelyFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) speed to be available.  By default, this method returns false. | 
| GetDisplayName (  ) | Returns a localized string that explains this action in short.  By default, this method returns [ActionInfo)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/GetDisplayName(TinyLife/Actions/ActionInfo).md). | 
| GetIconObject (  ) | Returns the map object that is displayed in the action queue in the top left of the screen.  Note that this value is ignored if this action's type has a [Texture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/TypeSettings.md).  By default, the [GetActionObject--1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetActionObject--1.md) is returned. | 
| GetNextAction ( [`CompletionType`](./Action.md) ) |  | 
| Initialize (  ) | This method is called when the action is first started by a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md).  Note that it is not called when the action gets added to the [ActionQueue](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), but when it is moved to [CurrentActions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md). | 
| IsCompleted (  ) | This method is called every update frame by a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) if this action [IsCurrent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) to check if it should be stopped.  If this returns a result other than [Completed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/CompletionType.md), [CompletionType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/OnCompleted(TinyLife/Actions/Action/CompletionType).md) will be called and the action is stopped.  By default, only [ForceFail](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) modifies the completion type, otherwise [Active](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/CompletionType.md) is returned. | 
| IsFullyInProgress (  ) | Returns whether this action is currently "properly" in progress.  This is used by [MultiAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/MultiAction.md) and [SocialAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) and returns true only once the first actions are completed or the conversation has started, respectively.  By default, this method returns true if [GetInProgressTime](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/GetInProgressTime.md) is greater than [Zero](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/TimeSpan.md). | 
| OnCompleted ( [`CompletionType`](./Action.md) ) |  | 
| TryForceFail ( [`CanExecuteResult`](./Action.md) ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | This method is called every update frame if this action [IsCurrent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md).  By default, only the [ElapsedTime](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) is modified in this method and [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject/ActionUpdate(TinyLife/Actions/Action,Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed,System/Boolean).md) is called. | 
| Validate ( [`Person`](./../Objects/Person.md) ) | Validates this action's data.  This is called when a map is loaded from disk.  When returning false on this method, the action is removed from the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md). | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanMultitask ( [`Action`](./Action.md), [`Action`](./Action.md) ) | A utility method that can be used whether the two [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) instances can currently be invoked together.  Internally, this checks if both actions return true on [Action)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/CanMultitask(TinyLife/Actions/Action).md). | 
| FindAllFreeFurniture ( [`Person`](./../Objects/Person.md), [`ObjectCategory`](./../Objects/ObjectCategory.md), [`FurnitureType`](./../Objects/FurnitureType.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)>, [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method to find a set of all [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) instances that are currently valid for interaction with the passed [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) | 
| FindAllFreePeople ( [`ActionType`](./ActionType.md), [`Person`](./../Objects/Person.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)>, [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | A helper method to find a set of all [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) instances that are currently valid for interaction with the passed [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) | 
| FindFreeFurniture ( [`Person`](./../Objects/Person.md), [`ObjectCategory`](./../Objects/ObjectCategory.md), [`FurnitureType`](./../Objects/FurnitureType.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)>, [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method to find the best [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) instance to interact with based on the given data.  Note that this method always returns a [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) related to the first result from [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/FindAllFreeFurniture(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory,TinyLife/Objects/FurnitureType,System/Boolean,System/Nullable{Microsoft/Xna/Framework/Vector2},System/Int32,System/Boolean).md). | 
| GetChair ( [`Furniture`](./../Objects/Furniture.md) ) | A helper method that returns a [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) with the [Chair](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) category that is closest to the given object which is on a desk or table.  The furniture returned is the one that the person should [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/Sit(TinyLife/Objects/Furniture,TinyLife/GameSpeed).md) on when interacting with the passed `deskObject`. | 


