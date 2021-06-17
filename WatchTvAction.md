#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## WatchTvAction Class
Watch tv action is the action that is created by the [TinyLife.Actions.ActionType.WatchTv](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.WatchTv 'TinyLife.Actions.ActionType.WatchTv') action types.  
This action class is exposed as its behavior is rather complex, taking into account the possible locations that a person can stand or sit while watching TV.  
See [GetViewers(Furniture, int)](WatchTvAction#TinyLife_Actions_WatchTvAction_GetViewers(TinyLife_Objects_Furniture_int) 'TinyLife.Actions.WatchTvAction.GetViewers(TinyLife.Objects.Furniture, int)'), [GetViewingArea(Furniture, int)](WatchTvAction#TinyLife_Actions_WatchTvAction_GetViewingArea(TinyLife_Objects_Furniture_int) 'TinyLife.Actions.WatchTvAction.GetViewingArea(TinyLife.Objects.Furniture, int)') and [GetSeating(Person, Furniture, int)](WatchTvAction#TinyLife_Actions_WatchTvAction_GetSeating(TinyLife_Objects_Person_TinyLife_Objects_Furniture_int) 'TinyLife.Actions.WatchTvAction.GetSeating(TinyLife.Objects.Person, TinyLife.Objects.Furniture, int)') for more information.  
```csharp
public class WatchTvAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; WatchTvAction  
### Methods
<a name='TinyLife_Actions_WatchTvAction_AndThenInitialize()'></a>
## WatchTvAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_WatchTvAction_AndThenIsCompleted()'></a>
## WatchTvAction.AndThenIsCompleted() Method
MultiAction version of [IsCompleted()](MultiAction#TinyLife_Actions_MultiAction_IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()').  
This method returns whether or not the main action is completed.  
```csharp
protected override TinyLife.Actions.Action.CompletionType AndThenIsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether the main action is completed
  
<a name='TinyLife_Actions_WatchTvAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## WatchTvAction.AndThenOnCompleted(CompletionType) Method
MultiAction version of [OnCompleted(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected override void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action
  
  
<a name='TinyLife_Actions_WatchTvAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## WatchTvAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_WatchTvAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_WatchTvAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_WatchTvAction_CanMultitask(TinyLife_Actions_Action)'></a>
## WatchTvAction.CanMultitask(Action) Method
Return true on this method if this action can be multi-tasked along with the passed [Action](Action 'TinyLife.Actions.Action').  
To actually check this property, [CanMultitask(Action, Action)](Action#TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)') should be used as it compares both objects.  
A multi-tasking is an action that [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') along with another action.  
By default, multi-tasking is disallowed for any action.  
```csharp
public override bool CanMultitask(TinyLife.Actions.Action other);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_CanMultitask(TinyLife_Actions_Action)_other'></a>
`other` [Action](Action 'TinyLife.Actions.Action')  
The action to multi-task with
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action can be multi-tasked
  
<a name='TinyLife_Actions_WatchTvAction_CreateFirstActions()'></a>
## WatchTvAction.CreateFirstActions() Method
Return a set of actions that should be executed before this action.  
Even if the yield statement is used, all actions will be collected into a list at the start of this action's invocation.  
If no action gets returned in this function, this action fails.  
If a null action is returned as the first item, no first actions will be executed.  
```csharp
protected override System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateFirstActions();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that sohuld run before this action
  
<a name='TinyLife_Actions_WatchTvAction_GetSeating(TinyLife_Objects_Person_TinyLife_Objects_Furniture_int)'></a>
## WatchTvAction.GetSeating(Person, Furniture, int) Method
Returns a furniture object that has the [Chair](ObjectCategory#TinyLife_Objects_ObjectCategory_Chair 'TinyLife.Objects.ObjectCategory.Chair') category and that is in the [GetViewingArea(Furniture, int)](WatchTvAction#TinyLife_Actions_WatchTvAction_GetViewingArea(TinyLife_Objects_Furniture_int) 'TinyLife.Actions.WatchTvAction.GetViewingArea(TinyLife.Objects.Furniture, int)') of the given tv  
```csharp
public static TinyLife.Objects.Furniture GetSeating(TinyLife.Objects.Person person, TinyLife.Objects.Furniture tv, int range=5);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_GetSeating(TinyLife_Objects_Person_TinyLife_Objects_Furniture_int)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to sit
  
<a name='TinyLife_Actions_WatchTvAction_GetSeating(TinyLife_Objects_Person_TinyLife_Objects_Furniture_int)_tv'></a>
`tv` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The tv whose screen should be visible
  
<a name='TinyLife_Actions_WatchTvAction_GetSeating(TinyLife_Objects_Person_TinyLife_Objects_Furniture_int)_range'></a>
`range` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The range of the viewing area, or 5 by default
  
#### Returns
[Furniture](Furniture 'TinyLife.Objects.Furniture')  
A seat, or null if there is none
  
<a name='TinyLife_Actions_WatchTvAction_GetViewers(TinyLife_Objects_Furniture_int)'></a>
## WatchTvAction.GetViewers(Furniture, int) Method
Returns a set of [Person](Person 'TinyLife.Objects.Person') instances that are currently executing an action that extends [WatchTvAction](WatchTvAction 'TinyLife.Actions.WatchTvAction') on the given tv  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> GetViewers(TinyLife.Objects.Furniture tv, int range=5);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_GetViewers(TinyLife_Objects_Furniture_int)_tv'></a>
`tv` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The tv
  
<a name='TinyLife_Actions_WatchTvAction_GetViewers(TinyLife_Objects_Furniture_int)_range'></a>
`range` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The range of the viewing area, or 5 by default
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Everyone watching the tv
  
<a name='TinyLife_Actions_WatchTvAction_GetViewingArea(TinyLife_Objects_Furniture_int)'></a>
## WatchTvAction.GetViewingArea(Furniture, int) Method
Returns a rectangle in world space that represents all possible positions for a [Person](Person 'TinyLife.Objects.Person') to stand or sit so they can see a tv's screen  
```csharp
public static MLEM.Misc.RectangleF GetViewingArea(TinyLife.Objects.Furniture tv, int range=5);
```
#### Parameters
<a name='TinyLife_Actions_WatchTvAction_GetViewingArea(TinyLife_Objects_Furniture_int)_tv'></a>
`tv` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The tv whose screen should be visible
  
<a name='TinyLife_Actions_WatchTvAction_GetViewingArea(TinyLife_Objects_Furniture_int)_range'></a>
`range` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The range of the viewing area, or 5 by default
  
#### Returns
[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The viewing area of the tv
  
<a name='TinyLife_Actions_WatchTvAction_IsFullyInProgress()'></a>
## WatchTvAction.IsFullyInProgress() Method
Returns whether this action is currently "properly" in progress.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, this method returns true if [GetInProgressTime()](Action#TinyLife_Actions_Action_GetInProgressTime() 'TinyLife.Actions.Action.GetInProgressTime()') is greater than [System.TimeSpan.Zero](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan.Zero 'System.TimeSpan.Zero').  
```csharp
public override bool IsFullyInProgress();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is fully in progress
  
