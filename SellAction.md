#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## SellAction Class
A sell action is an action where an item that can be picked up gets sold at a mailbox.  
Since this action can be invoked by clicking on the sold object, or by clicking on a mailbox while holding the sold object, [GetSoldObject&lt;T&gt;(ActionInfo)](SellAction#TinyLife_Actions_SellAction_GetSoldObject_T_(TinyLife_Actions_ActionInfo) 'TinyLife.Actions.SellAction.GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo)') should be used to return the correct object in both circumstances.  
```csharp
public class SellAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SellAction  
### Methods
<a name='TinyLife_Actions_SellAction_AndThenInitialize()'></a>
## SellAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_SellAction_AndThenIsCompleted()'></a>
## SellAction.AndThenIsCompleted() Method
MultiAction version of [IsCompleted()](MultiAction#TinyLife_Actions_MultiAction_IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()').  
This method returns whether or not the main action is completed.  
```csharp
protected override TinyLife.Actions.Action.CompletionType AndThenIsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether the main action is completed
  
<a name='TinyLife_Actions_SellAction_CreateFirstActions()'></a>
## SellAction.CreateFirstActions() Method
Return a set of actions that should be executed before this action.  
Even if the yield statement is used, all actions will be collected into a list at the start of this action's invocation.  
If no action gets returned in this function, this action fails.  
If a null action is returned as the first item, no first actions will be executed.  
```csharp
protected override System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateFirstActions();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that sohuld run before this action
  
<a name='TinyLife_Actions_SellAction_GetSoldObject_T_(TinyLife_Actions_ActionInfo)'></a>
## SellAction.GetSoldObject&lt;T&gt;(ActionInfo) Method
A helper method that returns the object that is being sold.  
This method returns the action object or the person's held object.  
```csharp
public static T GetSoldObject<T>(TinyLife.Actions.ActionInfo info)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Actions_SellAction_GetSoldObject_T_(TinyLife_Actions_ActionInfo)_T'></a>
`T`  
The type that the object is expected to be
  
#### Parameters
<a name='TinyLife_Actions_SellAction_GetSoldObject_T_(TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
#### Returns
[T](SellAction#TinyLife_Actions_SellAction_GetSoldObject_T_(TinyLife_Actions_ActionInfo)_T 'TinyLife.Actions.SellAction.GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo).T')  
The object, or null if there is none or it doesn't match the type
  
