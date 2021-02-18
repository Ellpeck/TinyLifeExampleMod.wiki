#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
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
- [SitAtDeskObjectAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](SitAtDeskObjectAction-SitAtDeskObjectAction(ActionType_ActionInfo) 'TinyLife.Actions.SitAtDeskObjectAction.SitAtDeskObjectAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Methods
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](SitAtDeskObjectAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.SitAtDeskObjectAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CreateFirstActions()](SitAtDeskObjectAction-CreateFirstActions() 'TinyLife.Actions.SitAtDeskObjectAction.CreateFirstActions()')
- [GetChair(TinyLife.Actions.ActionInfo)](SitAtDeskObjectAction-GetChair(ActionInfo) 'TinyLife.Actions.SitAtDeskObjectAction.GetChair(TinyLife.Actions.ActionInfo)')
- [GetChairSpot(TinyLife.Actions.ActionInfo)](SitAtDeskObjectAction-GetChairSpot(ActionInfo) 'TinyLife.Actions.SitAtDeskObjectAction.GetChairSpot(TinyLife.Actions.ActionInfo)')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](SitAtDeskObjectAction-GetNextAction(CompletionType) 'TinyLife.Actions.SitAtDeskObjectAction.GetNextAction(TinyLife.Actions.Action.CompletionType)')
