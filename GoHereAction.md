#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## GoHereAction Class
A go here action is an action that uses two underlying actions for its execution: an action where a person walks to a goal and an action where a person drives to a goal.  
This is the action class used by [TinyLife.Actions.ActionType.GoHere](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GoHere 'TinyLife.Actions.ActionType.GoHere').  
```csharp
public class GoHereAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; GoHereAction  
### Constructors
<a name='TinyLife_Actions_GoHereAction_GoHereAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## GoHereAction.GoHereAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public GoHereAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_GoHereAction_GoHereAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_GoHereAction_GoHereAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Methods
<a name='TinyLife_Actions_GoHereAction_AndThenInitialize()'></a>
## GoHereAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_GoHereAction_AndThenIsCompleted()'></a>
## GoHereAction.AndThenIsCompleted() Method
MultiAction version of [IsCompleted()](MultiAction#TinyLife_Actions_MultiAction_IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()').  
This method returns whether or not the main action is completed.  
```csharp
protected override TinyLife.Actions.Action.CompletionType AndThenIsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether the main action is completed
  
<a name='TinyLife_Actions_GoHereAction_CanCancel(TinyLife_Actions_Action)'></a>
## GoHereAction.CanCancel(Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](GoHereAction#TinyLife_Actions_GoHereAction_CanCancel(TinyLife_Actions_Action)_cancelSource 'TinyLife.Actions.GoHereAction.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public override bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife_Actions_GoHereAction_CanCancel(TinyLife_Actions_Action)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled
  
<a name='TinyLife_Actions_GoHereAction_CreateFirstActions()'></a>
## GoHereAction.CreateFirstActions() Method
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
  
<a name='TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)'></a>
## GoHereAction.ShouldFail(Action, CompletionType) Method
A method that returns whether or not this main action should fail if the previous or next [completedAction](GoHereAction#TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completedAction 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completedAction') completed with the given [completion](GoHereAction#TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion').  
By default, this method returns true only if [completion](GoHereAction#TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion') is not [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed').  
```csharp
protected override bool ShouldFail(TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completedAction'></a>
`completedAction` [Action](Action 'TinyLife.Actions.Action')  
The action that has completed
  
<a name='TinyLife_Actions_GoHereAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if we should fail due to this completion
  
