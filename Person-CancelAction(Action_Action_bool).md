#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool) Method
Tries to cancel the given action, removing it from [CurrentActions](./Person-CurrentActions.md 'TinyLife.Objects.Person.CurrentActions') or [ActionQueue](./Person-ActionQueue.md 'TinyLife.Objects.Person.ActionQueue') in the process.  
If the action in question cannot be canceled, this method returns false.  
```csharp
public bool CancelAction(TinyLife.Actions.Action action, TinyLife.Actions.Action cancelSource=null, bool force=false);
```
#### Parameters
<a name='TinyLife-Objects-Person-CancelAction(TinyLife-Actions-Action_TinyLife-Actions-Action_bool)-action'></a>
`action` [Action](./Action.md 'TinyLife.Actions.Action')  
The action to cancel  
  
<a name='TinyLife-Objects-Person-CancelAction(TinyLife-Actions-Action_TinyLife-Actions-Action_bool)-cancelSource'></a>
`cancelSource` [Action](./Action.md 'TinyLife.Actions.Action')  
The action that is responsible for this cancelation, or null by default  
  
<a name='TinyLife-Objects-Person-CancelAction(TinyLife-Actions-Action_TinyLife-Actions-Action_bool)-force'></a>
`force` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to cancel the action even if [CanCancel(TinyLife.Actions.Action)](./Action-CanCancel(Action).md 'TinyLife.Actions.Action.CanCancel(TinyLife.Actions.Action)') returns false  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action could be canceled successfully  
