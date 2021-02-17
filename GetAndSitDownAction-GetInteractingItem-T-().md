#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[GetAndSitDownAction](./GetAndSitDownAction.md 'TinyLife.Actions.GetAndSitDownAction')
## GetAndSitDownAction.GetInteractingItem&lt;T&gt;() Method
A helper method that returns the item instance that is currently being interacted with in this action.  
Since this action type is rather complex, this is the favored way over [GetActionObject&lt;T&gt;()](./ActionInfo-GetActionObject-T-().md 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
```csharp
protected T GetInteractingItem<T>();
```
#### Type parameters
<a name='TinyLife-Actions-GetAndSitDownAction-GetInteractingItem-T-()-T'></a>
`T`  
The type that the object is expected to be  
  
#### Returns
[T](#TinyLife-Actions-GetAndSitDownAction-GetInteractingItem-T-()-T 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItem&lt;T&gt;().T')  
The object, or null if there is none  
