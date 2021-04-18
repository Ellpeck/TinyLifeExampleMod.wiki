#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## SitAtDeskObjectAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class SitAtDeskObjectAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SitAtDeskObjectAction  

Derived  
&#8627; [ComputerAction](ComputerAction 'TinyLife.Actions.ComputerAction')  
### Constructors
<a name='TinyLife_Actions_SitAtDeskObjectAction_SitAtDeskObjectAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## SitAtDeskObjectAction.SitAtDeskObjectAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
protected SitAtDeskObjectAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SitAtDeskObjectAction_SitAtDeskObjectAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_SitAtDeskObjectAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Methods
<a name='TinyLife_Actions_SitAtDeskObjectAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## SitAtDeskObjectAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_SitAtDeskObjectAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_CreateFirstActions()'></a>
## SitAtDeskObjectAction.CreateFirstActions() Method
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
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetChair(TinyLife_Actions_ActionInfo)'></a>
## SitAtDeskObjectAction.GetChair(ActionInfo) Method
Helper method that returns [GetChair(ActionInfo)](SitAtDeskObjectAction#TinyLife_Actions_SitAtDeskObjectAction_GetChair(TinyLife_Actions_ActionInfo) 'TinyLife.Actions.SitAtDeskObjectAction.GetChair(TinyLife.Actions.ActionInfo)') for the action object of the given action info.  
```csharp
protected static TinyLife.Objects.Furniture GetChair(TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetChair(TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
#### Returns
[Furniture](Furniture 'TinyLife.Objects.Furniture')  
The chair
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetChairSpot(TinyLife_Actions_ActionInfo)'></a>
## SitAtDeskObjectAction.GetChairSpot(ActionInfo) Method
Helper method that returns the first valid action spot of the chair returned in [GetChair(ActionInfo)](SitAtDeskObjectAction#TinyLife_Actions_SitAtDeskObjectAction_GetChair(TinyLife_Actions_ActionInfo) 'TinyLife.Actions.SitAtDeskObjectAction.GetChair(TinyLife.Actions.ActionInfo)')
```csharp
public static TinyLife.Actions.ActionInfo GetChairSpot(TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetChairSpot(TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
An action info, or null if there is none or there is no chair
  
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetNextAction(TinyLife_Actions_Action_CompletionType)'></a>
## SitAtDeskObjectAction.GetNextAction(CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public override TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_SitAtDeskObjectAction_GetNextAction(TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The follow-up action
  
