#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction')
## GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType) Method
A helper method that returns the item instance that is currently being interacted with in this action.  
Since this action type is rather complex, this is the favored way over [GetActionObject&lt;T&gt;()](ActionInfo-GetActionObject-T-() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
```csharp
public static T GetInteractingItemForAction<T>(TinyLife.Actions.ActionInfo info, TinyLife.Objects.FurnitureType workItem)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Actions-GetAndSitDownAction-GetInteractingItemForAction-T-(TinyLife-Actions-ActionInfo_TinyLife-Objects-FurnitureType)-T'></a>
`T`  
The type that the object is expected to be  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Actions-GetAndSitDownAction-GetInteractingItemForAction-T-(TinyLife-Actions-ActionInfo_TinyLife-Objects-FurnitureType)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
  
<a name='TinyLife-Actions-GetAndSitDownAction-GetInteractingItemForAction-T-(TinyLife-Actions-ActionInfo_TinyLife-Objects-FurnitureType)-workItem'></a>
`workItem` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
  
#### Returns
[T](#TinyLife-Actions-GetAndSitDownAction-GetInteractingItemForAction-T-(TinyLife-Actions-ActionInfo_TinyLife-Objects-FurnitureType)-T 'TinyLife.Actions.GetAndSitDownAction.GetInteractingItemForAction&lt;T&gt;(TinyLife.Actions.ActionInfo, TinyLife.Objects.FurnitureType).T')  
The object, or null if there is none  
