#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## MultiAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](./Person.md 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class MultiAction : Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](./Action.md 'TinyLife.Actions.Action') &#129106; MultiAction  

Derived  
&#8627; [GetAndSitDownAction](./GetAndSitDownAction.md 'TinyLife.Actions.GetAndSitDownAction')  
&#8627; [GoHereAction](./GoHereAction.md 'TinyLife.Actions.GoHereAction')  
&#8627; [OutOfTownAction](./OutOfTownAction.md 'TinyLife.Actions.OutOfTownAction')  
&#8627; [SellAction](./SellAction.md 'TinyLife.Actions.SellAction')  
&#8627; [SitAction](./SitAction.md 'TinyLife.Actions.SitAction')  
&#8627; [SitAtDeskObjectAction](./SitAtDeskObjectAction.md 'TinyLife.Actions.SitAtDeskObjectAction')  
### Constructors
- [MultiAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./MultiAction-MultiAction(ActionType_ActionInfo).md 'TinyLife.Actions.MultiAction.MultiAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Properties
- [FirstActions](./MultiAction-FirstActions.md 'TinyLife.Actions.MultiAction.FirstActions')
- [MainElapsedTime](./MultiAction-MainElapsedTime.md 'TinyLife.Actions.MultiAction.MainElapsedTime')
- [NextActions](./MultiAction-NextActions.md 'TinyLife.Actions.MultiAction.NextActions')
### Methods
- [AndThenInitialize()](./MultiAction-AndThenInitialize().md 'TinyLife.Actions.MultiAction.AndThenInitialize()')
- [AndThenIsCompleted()](./MultiAction-AndThenIsCompleted().md 'TinyLife.Actions.MultiAction.AndThenIsCompleted()')
- [AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)](./MultiAction-AndThenOnCompleted(CompletionType).md 'TinyLife.Actions.MultiAction.AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./MultiAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.MultiAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CanCancel(TinyLife.Actions.Action)](./MultiAction-CanCancel(Action).md 'TinyLife.Actions.MultiAction.CanCancel(TinyLife.Actions.Action)')
- [CreateFirstActions()](./MultiAction-CreateFirstActions().md 'TinyLife.Actions.MultiAction.CreateFirstActions()')
- [CreateNextActions(TinyLife.Actions.Action.CompletionType)](./MultiAction-CreateNextActions(CompletionType).md 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)')
- [GetInProgressTime()](./MultiAction-GetInProgressTime().md 'TinyLife.Actions.MultiAction.GetInProgressTime()')
- [GoToActionLocation(TinyLife.Objects.ObjectCategory)](./MultiAction-GoToActionLocation(ObjectCategory).md 'TinyLife.Actions.MultiAction.GoToActionLocation(TinyLife.Objects.ObjectCategory)')
- [Initialize()](./MultiAction-Initialize().md 'TinyLife.Actions.MultiAction.Initialize()')
- [IsCompleted()](./MultiAction-IsCompleted().md 'TinyLife.Actions.MultiAction.IsCompleted()')
- [OnBetweenActions(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](./MultiAction-OnBetweenActions(GameTime_TimeSpan_GameSpeed_Action_CompletionType).md 'TinyLife.Actions.MultiAction.OnBetweenActions(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](./MultiAction-OnCompleted(CompletionType).md 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](./MultiAction-ShouldFail(Action_CompletionType).md 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./MultiAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](./MultiAction-Validate(Person).md 'TinyLife.Actions.MultiAction.Validate(TinyLife.Objects.Person)')
