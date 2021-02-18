#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[SitAtDeskObjectAction](SitAtDeskObjectAction 'TinyLife.Actions.SitAtDeskObjectAction')
## SitAtDeskObjectAction.GetNextAction(TinyLife.Actions.Action.CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public override TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife-Actions-SitAtDeskObjectAction-GetNextAction(TinyLife-Actions-Action-CompletionType)-completion'></a>
`completion` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with  
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The follow-up action  
