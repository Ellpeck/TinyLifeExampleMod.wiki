#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.GetNextAction(TinyLife.Actions.Action.CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public virtual TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife-Actions-Action-GetNextAction(TinyLife-Actions-Action-CompletionType)-completion'></a>
`completion` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with  
  
#### Returns
[Action](./Action.md 'TinyLife.Actions.Action')  
The follow-up action  
