#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.ActionQueue Field
The actions that are currently enqueued to be executed by this person.  
Each entry is the action that is enqueued along with a boolean value that represents whether this action was started automatically (true) or manually (false).  
Use [EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)](./Person-EnqueueAction(ActionType_ActionInfo_bool_Nullable-ActionVariety-_bool_bool).md 'TinyLife.Objects.Person.EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)') and [CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)](./Person-CancelAction(Action_Action_bool).md 'TinyLife.Objects.Person.CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)') to modify this list.  
```csharp
public readonly List<(Action,bool)> ActionQueue;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Action](./Action.md 'TinyLife.Actions.Action')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
