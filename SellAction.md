#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## SellAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public class SellAction : TinyLife.Actions.MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SellAction  
### Methods
- [AndThenInitialize()](SellAction-AndThenInitialize() 'TinyLife.Actions.SellAction.AndThenInitialize()')
- [AndThenIsCompleted()](SellAction-AndThenIsCompleted() 'TinyLife.Actions.SellAction.AndThenIsCompleted()')
- [CreateFirstActions()](SellAction-CreateFirstActions() 'TinyLife.Actions.SellAction.CreateFirstActions()')
- [GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo)](SellAction-GetSoldObject-T-(ActionInfo) 'TinyLife.Actions.SellAction.GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo)')
