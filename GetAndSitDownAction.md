#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## GetAndSitDownAction Class
A get-and-sit-down action is an action where a person gets an action object that can be picked up (like a plate of food) and interacts with it on a chair or at a standing desk.  
This action considers a multitude of possible circumstances for the action, including the item being on a counter, on the ground, already on a valid table, in the person's hand, and more.  
Note that [GetInteractingItemForAction&lt;T&gt;(ActionInfo, FurnitureType[])](GetAndSitDownAction#TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__) 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType[])') should be used to ensure that the correct interaction item is returned in every circumstance.  
```csharp
public abstract class GetAndSitDownAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; GetAndSitDownAction  
### Constructors
<a name='TinyLife_Actions_GetAndSitDownAction_GetAndSitDownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## GetAndSitDownAction.GetAndSitDownAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
protected GetAndSitDownAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_GetAndSitDownAction_GetAndSitDownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetAndSitDownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Properties
<a name='TinyLife_Actions_GetAndSitDownAction_AllowStandingDesk'></a>
## GetAndSitDownAction.AllowStandingDesk Property
A property that determines whether this action can be executed at a [StandingDesk](ObjectCategory#TinyLife_Objects_ObjectCategory_StandingDesk 'TinyLife.Objects.ObjectCategory.StandingDesk')
```csharp
protected abstract bool AllowStandingDesk { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_GetAndSitDownAction_ForceTable'></a>
## GetAndSitDownAction.ForceTable Property
A property that determines whether this action requires a table to be executed.  
If this value is false, the person is able to sit down on a chair or a bench without a table if there is none present.  
```csharp
protected abstract bool ForceTable { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_GetAndSitDownAction_WorkItems'></a>
## GetAndSitDownAction.WorkItems Property
An array of [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') instances that represents all ietms which can be gotten and sat down with.  
This array is used to check the validity of a person's held item and items on tables.  
```csharp
protected abstract TinyLife.Objects.FurnitureType[] WorkItems { get; }
```
#### Property Value
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Methods
<a name='TinyLife_Actions_GetAndSitDownAction_AndThenInitialize()'></a>
## GetAndSitDownAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_GetAndSitDownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## GetAndSitDownAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_GetAndSitDownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_GetAndSitDownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_GetAndSitDownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_GetAndSitDownAction_CreateFirstActions()'></a>
## GetAndSitDownAction.CreateFirstActions() Method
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
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetIconObject()'></a>
## GetAndSitDownAction.GetIconObject() Method
Returns the map object that is displayed in the action queue in the top left of the screen.  
Note that this value is ignored if this action's type has a [Texture](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Texture 'TinyLife.Actions.ActionType.TypeSettings.Texture').  
By default, the [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is returned.  
```csharp
public override TinyLife.Objects.MapObject GetIconObject();
```
#### Returns
[MapObject](MapObject 'TinyLife.Objects.MapObject')  
The icon object
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItem_T_()'></a>
## GetAndSitDownAction.GetInteractingItem&lt;T&gt;() Method
A helper method that returns the item instance that is currently being interacted with in this action.  
Since this action type is rather complex, this is the favored way over [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
```csharp
protected T GetInteractingItem<T>()
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItem_T_()_T'></a>
`T`  
The type that the object is expected to be
  
#### Returns
[T](GetAndSitDownAction#TinyLife_Actions_GetAndSitDownAction_GetInteractingItem_T_()_T 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItem&lt;T&gt;().T')  
The object, or null if there is none
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__)'></a>
## GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(ActionInfo, FurnitureType[]) Method
A helper method that returns the item instance that is currently being interacted with in this action.  
Since this action type is rather complex, this is the favored way over [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
```csharp
public static T GetInteractingItemForAction<T>(TinyLife.Actions.ActionInfo info, params TinyLife.Objects.FurnitureType[] workItems)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__)_T'></a>
`T`  
The type that the object is expected to be
  
#### Parameters
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__)_workItems'></a>
`workItems` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[T](GetAndSitDownAction#TinyLife_Actions_GetAndSitDownAction_GetInteractingItemForAction_T_(TinyLife_Actions_ActionInfo_TinyLife_Objects_FurnitureType__)_T 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType[]).T')  
The object, or null if there is none
  
<a name='TinyLife_Actions_GetAndSitDownAction_GetNextAction(TinyLife_Actions_Action_CompletionType)'></a>
## GetAndSitDownAction.GetNextAction(CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public override TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_GetAndSitDownAction_GetNextAction(TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The follow-up action
  
