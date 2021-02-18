#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## SitAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public class SitAction : TinyLife.Actions.MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SitAction  
### Constructors
- [SitAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](SitAction-SitAction(ActionType_ActionInfo) 'TinyLife.Actions.SitAction.SitAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Methods
- [AndThenInitialize()](SitAction-AndThenInitialize() 'TinyLife.Actions.SitAction.AndThenInitialize()')
- [AndThenIsCompleted()](SitAction-AndThenIsCompleted() 'TinyLife.Actions.SitAction.AndThenIsCompleted()')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](SitAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.SitAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CanMultitask(TinyLife.Actions.Action)](SitAction-CanMultitask(Action) 'TinyLife.Actions.SitAction.CanMultitask(TinyLife.Actions.Action)')
- [CreateFirstActions()](SitAction-CreateFirstActions() 'TinyLife.Actions.SitAction.CreateFirstActions()')
