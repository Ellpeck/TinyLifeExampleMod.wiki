#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## UnderlyingAction Class
An UnderlyingAction is a class that can instantiate a single [Action](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Action 'TinyLife.Actions.UnderlyingAction.Action') that will be executed as part of the action it is used in.  
Note that, when using this class, [Update(GameTime, TimeSpan, GameSpeed)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.UnderlyingAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)'), [Validate(Person)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Validate(TinyLife_Objects_Person) 'TinyLife.Actions.UnderlyingAction.Validate(TinyLife.Objects.Person)') and especially [OnCompleted(CompletionType)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.UnderlyingAction.OnCompleted(TinyLife.Actions.Action.CompletionType)') have to be called in the appropriate places.  
```csharp
public class UnderlyingAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; UnderlyingAction  
### Properties
<a name='TinyLife_Actions_UnderlyingAction_Action'></a>
## UnderlyingAction.Action Property
The underlying action.  
This should be initialized using [Initialize(ActionType, ActionInfo, bool, bool)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool) 'TinyLife.Actions.UnderlyingAction.Initialize(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, bool)').  
```csharp
public TinyLife.Actions.Action Action { get; set; }
```
#### Property Value
[Action](Action 'TinyLife.Actions.Action')
  
### Methods
<a name='TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool)'></a>
## UnderlyingAction.Initialize(ActionType, ActionInfo, bool, bool) Method
Initializes the underlying action of this action  
```csharp
public TinyLife.Actions.Action Initialize(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info, bool automatic=false, bool force=true);
```
#### Parameters
<a name='TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action to initialize
  
<a name='TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The info to pass to the action
  
<a name='TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action should be considered [StartedAutomatically](Action#TinyLife_Actions_Action_StartedAutomatically 'TinyLife.Actions.Action.StartedAutomatically')
  
<a name='TinyLife_Actions_UnderlyingAction_Initialize(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_bool)_force'></a>
`force` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action should be created even if [CanExecute(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecute(TinyLife.Actions.ActionInfo, bool)') returns false
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
  
<a name='TinyLife_Actions_UnderlyingAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## UnderlyingAction.OnCompleted(CompletionType) Method
Calls this underlying action's [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') method.  
This should be called for any completion type that the action that uses this underlying action experiences, even [Canceled](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Canceled 'TinyLife.Actions.Action.CompletionType.Canceled') and [Failed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Failed 'TinyLife.Actions.Action.CompletionType.Failed').  
If the underlying action is null or already completed, this method has no effect.  
```csharp
public void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_UnderlyingAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion type
  
  
<a name='TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## UnderlyingAction.Update(GameTime, TimeSpan, GameSpeed) Method
Updates the [Action](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Action 'TinyLife.Actions.UnderlyingAction.Action'), if it exists.  
This action should be called at the end of [Update(GameTime, TimeSpan, GameSpeed)](Action#TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') or any derived methods.  
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
<a name='TinyLife_Actions_UnderlyingAction_Validate(TinyLife_Objects_Person)'></a>
## UnderlyingAction.Validate(Person) Method
Validates this action container and its [Action](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Action 'TinyLife.Actions.UnderlyingAction.Action').  
This method should be called in [Validate(Person)](Action#TinyLife_Actions_Action_Validate(TinyLife_Objects_Person) 'TinyLife.Actions.Action.Validate(TinyLife.Objects.Person)').  
```csharp
public void Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_UnderlyingAction_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
  
