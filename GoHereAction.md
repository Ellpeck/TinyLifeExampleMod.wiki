#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## GoHereAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public class GoHereAction : TinyLife.Actions.MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; GoHereAction  
### Constructors
- [GoHereAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](GoHereAction-GoHereAction(ActionType_ActionInfo) 'TinyLife.Actions.GoHereAction.GoHereAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Methods
- [AndThenInitialize()](GoHereAction-AndThenInitialize() 'TinyLife.Actions.GoHereAction.AndThenInitialize()')
- [AndThenIsCompleted()](GoHereAction-AndThenIsCompleted() 'TinyLife.Actions.GoHereAction.AndThenIsCompleted()')
- [CanCancel(TinyLife.Actions.Action)](GoHereAction-CanCancel(Action) 'TinyLife.Actions.GoHereAction.CanCancel(TinyLife.Actions.Action)')
- [CreateFirstActions()](GoHereAction-CreateFirstActions() 'TinyLife.Actions.GoHereAction.CreateFirstActions()')
- [ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](GoHereAction-ShouldFail(Action_CompletionType) 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)')
