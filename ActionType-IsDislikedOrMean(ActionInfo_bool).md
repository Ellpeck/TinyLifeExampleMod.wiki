#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.IsDislikedOrMean(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action is executed manually, the given [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s person has the [TinyLife.PersonalityType.Mean](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Mean 'TinyLife.PersonalityType.Mean') personality type, or if the interaction partner has the [Disliked](RelationshipType#RelationshipType-Disliked 'TinyLife.RelationshipType.Disliked') relationship type (or lower).  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsDislikedOrMean(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsDislikedOrMean(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsDislikedOrMean(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if any of the conditions are met, otherwise [Hidden](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')  
