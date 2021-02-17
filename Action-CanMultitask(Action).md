#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.CanMultitask(TinyLife.Actions.Action) Method
Return true on this method if this action can be multi-tasked along with the passed [Action](./Action.md 'TinyLife.Actions.Action').  
To actually check this property, [CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)](./Action-CanMultitask(Action_Action).md 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)') should be used as it compares both objects.  
A multi-tasking is an action that [IsCurrent](./Action-IsCurrent.md 'TinyLife.Actions.Action.IsCurrent') along with another action.  
By default, multi-tasking is disallowed for any action.  
```csharp
public virtual bool CanMultitask(TinyLife.Actions.Action other);
```
#### Parameters
<a name='TinyLife-Actions-Action-CanMultitask(TinyLife-Actions-Action)-other'></a>
`other` [Action](./Action.md 'TinyLife.Actions.Action')  
The action to multi-task with  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action can be multi-tasked  
