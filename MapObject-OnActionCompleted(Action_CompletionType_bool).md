#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[MapObject](MapObject 'TinyLife.Objects.MapObject')
## MapObject.OnActionCompleted(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType, bool) Method
This method is called when an [Action](Action 'TinyLife.Actions.Action') that this object is involved in is completed.  
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](ActionInfo-GetInvolvedObjects-T-(ObjectCategory) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') includes this object  
```csharp
public virtual void OnActionCompleted(TinyLife.Actions.Action action, TinyLife.Actions.Action.CompletionType type, bool isAuxiliary);
```
#### Parameters
<a name='TinyLife-Objects-MapObject-OnActionCompleted(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType_bool)-action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action  
  
<a name='TinyLife-Objects-MapObject-OnActionCompleted(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType_bool)-type'></a>
`type` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type of the action's completion  
  
<a name='TinyLife-Objects-MapObject-OnActionCompleted(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType_bool)-isAuxiliary'></a>
`isAuxiliary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object counts as an auxiliary object. If this value is false, the object is th e[ActionObject](ActionInfo-ActionObject 'TinyLife.Actions.ActionInfo.ActionObject')  
  
