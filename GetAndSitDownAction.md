#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## GetAndSitDownAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class GetAndSitDownAction : TinyLife.Actions.MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; GetAndSitDownAction  
### Methods
- [AndThenInitialize()](GetAndSitDownAction-AndThenInitialize() 'TinyLife.Actions.GetAndSitDownAction.AndThenInitialize()')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](GetAndSitDownAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.GetAndSitDownAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CreateFirstActions()](GetAndSitDownAction-CreateFirstActions() 'TinyLife.Actions.GetAndSitDownAction.CreateFirstActions()')
- [GetIconObject()](GetAndSitDownAction-GetIconObject() 'TinyLife.Actions.GetAndSitDownAction.GetIconObject()')
- [GetInteractingItem&lt;T&gt;()](GetAndSitDownAction-GetInteractingItem-T-() 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItem&lt;T&gt;()')
- [GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType)](GetAndSitDownAction-GetInteractingItemForAction-T-(ActionInfo_FurnitureType) 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType)')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](GetAndSitDownAction-GetNextAction(CompletionType) 'TinyLife.Actions.GetAndSitDownAction.GetNextAction(TinyLife.Actions.Action.CompletionType)')
