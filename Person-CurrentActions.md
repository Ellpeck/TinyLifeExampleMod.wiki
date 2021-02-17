#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.CurrentActions Field
The actions that are currently being executed by this person.  
Use [EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)](./Person-EnqueueAction(ActionType_ActionInfo_bool_Nullable-ActionVariety-_bool_bool).md 'TinyLife.Objects.Person.EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)') and [CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)](./Person-CancelAction(Action_Action_bool).md 'TinyLife.Objects.Person.CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)') to modify this list.  
```csharp
public readonly List<Action> CurrentActions;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Action](./Action.md 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
