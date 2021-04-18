#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ComputerAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class ComputerAction : TinyLife.Actions.SitAtDeskObjectAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; [SitAtDeskObjectAction](SitAtDeskObjectAction 'TinyLife.Actions.SitAtDeskObjectAction') &#129106; ComputerAction  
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
  
  
