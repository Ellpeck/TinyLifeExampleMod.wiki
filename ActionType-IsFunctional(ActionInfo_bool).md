#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.IsFunctional(TinyLife.Actions.ActionInfo, bool) Method
A helper method inteded to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action object is broken or if utilities are disabled ([AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)](Household-AreUtilitiesDisabled(Nullable-TimeSpan-) 'TinyLife.World.Household.AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)')) for the lot that the object is on  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsFunctional(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsFunctional(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsFunctional(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[ObjectBroken](ActionType-CanExecuteResult#ActionType-CanExecuteResult-ObjectBroken 'TinyLife.Actions.ActionType.CanExecuteResult.ObjectBroken') if the object is broken, [UtilitiesDisabled](ActionType-CanExecuteResult#ActionType-CanExecuteResult-UtilitiesDisabled 'TinyLife.Actions.ActionType.CanExecuteResult.UtilitiesDisabled') if utilities are disabled, or otherwise [Valid](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid')  
