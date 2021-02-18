#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult) Method
This is an external version of [ForceFail](Action-ForceFail 'TinyLife.Actions.Action.ForceFail') which can be called from outside sources, like a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') object.  
A reason is provided that can be used to decide whether the external object can cause this action to fail.  
By default, this action sets [ForceFail](Action-ForceFail 'TinyLife.Actions.Action.ForceFail') to true and returns true always.  
```csharp
public virtual bool TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult reason);
```
#### Parameters
<a name='TinyLife-Actions-Action-TryForceFail(TinyLife-Actions-ActionType-CanExecuteResult)-reason'></a>
`reason` [ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The reason for this action to fail  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action was successfully forced to fail (if returning true, [ForceFail](Action-ForceFail 'TinyLife.Actions.Action.ForceFail') should also be set to true)  
