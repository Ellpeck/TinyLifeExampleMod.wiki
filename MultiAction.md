#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## MultiAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class MultiAction : TinyLife.Actions.Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; MultiAction  

Derived  
&#8627; [GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction')  
&#8627; [GoHereAction](GoHereAction 'TinyLife.Actions.GoHereAction')  
&#8627; [OutOfTownAction](OutOfTownAction 'TinyLife.Actions.OutOfTownAction')  
&#8627; [SellAction](SellAction 'TinyLife.Actions.SellAction')  
&#8627; [SitAction](SitAction 'TinyLife.Actions.SitAction')  
&#8627; [SitAtDeskObjectAction](SitAtDeskObjectAction 'TinyLife.Actions.SitAtDeskObjectAction')  
### Constructors
- [MultiAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](MultiAction-MultiAction(ActionType_ActionInfo) 'TinyLife.Actions.MultiAction.MultiAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Properties
- [FirstActions](MultiAction-FirstActions 'TinyLife.Actions.MultiAction.FirstActions')
- [MainElapsedTime](MultiAction-MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime')
- [NextActions](MultiAction-NextActions 'TinyLife.Actions.MultiAction.NextActions')
### Methods
- [AndThenInitialize()](MultiAction-AndThenInitialize() 'TinyLife.Actions.MultiAction.AndThenInitialize()')
- [AndThenIsCompleted()](MultiAction-AndThenIsCompleted() 'TinyLife.Actions.MultiAction.AndThenIsCompleted()')
- [AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)](MultiAction-AndThenOnCompleted(CompletionType) 'TinyLife.Actions.MultiAction.AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](MultiAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.MultiAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CanCancel(TinyLife.Actions.Action)](MultiAction-CanCancel(Action) 'TinyLife.Actions.MultiAction.CanCancel(TinyLife.Actions.Action)')
- [CreateFirstActions()](MultiAction-CreateFirstActions() 'TinyLife.Actions.MultiAction.CreateFirstActions()')
- [CreateNextActions(TinyLife.Actions.Action.CompletionType)](MultiAction-CreateNextActions(CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)')
- [GetInProgressTime()](MultiAction-GetInProgressTime() 'TinyLife.Actions.MultiAction.GetInProgressTime()')
- [GoToActionLocation(TinyLife.Objects.ObjectCategory)](MultiAction-GoToActionLocation(ObjectCategory) 'TinyLife.Actions.MultiAction.GoToActionLocation(TinyLife.Objects.ObjectCategory)')
- [Initialize()](MultiAction-Initialize() 'TinyLife.Actions.MultiAction.Initialize()')
- [IsCompleted()](MultiAction-IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()')
- [OnBetweenActions(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](MultiAction-OnBetweenActions(GameTime_TimeSpan_GameSpeed_Action_CompletionType) 'TinyLife.Actions.MultiAction.OnBetweenActions(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](MultiAction-OnCompleted(CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](MultiAction-ShouldFail(Action_CompletionType) 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](MultiAction-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](MultiAction-Validate(Person) 'TinyLife.Actions.MultiAction.Validate(TinyLife.Objects.Person)')
