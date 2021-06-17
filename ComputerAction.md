#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ComputerAction Class
A computer action is an action that is executed at a computer.  
Using this class automatically turns the computer on ([TurnOn(string)](ScreenObject#TinyLife_Objects_ScreenObject_TurnOn(string) 'TinyLife.Objects.ScreenObject.TurnOn(string)')) and plays a typing sound.  
```csharp
public abstract class ComputerAction : TinyLife.Actions.WorkAtDeskObjectAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; [WorkAtDeskObjectAction](WorkAtDeskObjectAction 'TinyLife.Actions.WorkAtDeskObjectAction') &#129106; ComputerAction  
### Constructors
<a name='TinyLife_Actions_ComputerAction_ComputerAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## ComputerAction.ComputerAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
protected ComputerAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_ComputerAction_ComputerAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_ComputerAction_ComputerAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Properties
<a name='TinyLife_Actions_ComputerAction_ScreenContent'></a>
## ComputerAction.ScreenContent Property
The name of the image that should be displayed on the computer's screen.  
This is passed to [TurnOn(string)](ScreenObject#TinyLife_Objects_ScreenObject_TurnOn(string) 'TinyLife.Objects.ScreenObject.TurnOn(string)').  
```csharp
protected abstract string ScreenContent { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
<a name='TinyLife_Actions_ComputerAction_AndThenInitialize()'></a>
## ComputerAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_ComputerAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## ComputerAction.AndThenOnCompleted(CompletionType) Method
MultiAction version of [OnCompleted(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected override void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_ComputerAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action
  
  
<a name='TinyLife_Actions_ComputerAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## ComputerAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_ComputerAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_ComputerAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_ComputerAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
