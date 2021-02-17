#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.IsReadyForRomance(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the [Person](./ActionInfo-Person.md 'TinyLife.Actions.ActionInfo.Person') and their interaction partner are [Unrelated](./GenealogyType.md#GenealogyType-Unrelated 'TinyLife.GenealogyType.Unrelated') and whether the action is executed manually or their [RomanceLevel](./Relationship-RomanceLevel.md 'TinyLife.Relationship.RomanceLevel') is higher than 0.  
This method will also return [TooSad](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-TooSad 'TinyLife.Actions.ActionType.CanExecuteResult.TooSad') if the person is currently feeling [TinyLife.Emotions.EmotionType.Sad](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Sad 'TinyLife.Emotions.EmotionType.Sad').  
This method should be used for [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction') actions that are romantic in nature.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsReadyForRomance(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsReadyForRomance(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsReadyForRomance(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if any of the conditions are met, otherwise [Hidden](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')  
