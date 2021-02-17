#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool) Method
Enqueues the given action into [ActionQueue](./Person-ActionQueue.md 'TinyLife.Objects.Person.ActionQueue') to be executed later.  
```csharp
public TinyLife.Actions.Action EnqueueAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info, bool automatic, System.Nullable<TinyLife.Actions.ActionVariety> variety=null, bool priority=false, bool force=false);
```
#### Parameters
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-type'></a>
`type` [ActionType](./ActionType.md 'TinyLife.Actions.ActionType')  
The type of action to enqueue  
  
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action information  
  
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is considered to have started automatically (or invoked by a player)  
  
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-variety'></a>
`variety` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ActionVariety](./ActionVariety.md 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The variety of the action to start, or null if this action has no varieties  
  
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-priority'></a>
`priority` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to add this action to the start of the action queue rather than the end  
  
<a name='TinyLife-Objects-Person-EnqueueAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_System-Nullable-TinyLife-Actions-ActionVariety-_bool_bool)-force'></a>
`force` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to start the action even if [CanExecute](./ActionType-TypeSettings-CanExecute.md 'TinyLife.Actions.ActionType.TypeSettings.CanExecute') returns false  
  
#### Returns
[Action](./Action.md 'TinyLife.Actions.Action')  
The created action, or null if the action cannot be executed  
