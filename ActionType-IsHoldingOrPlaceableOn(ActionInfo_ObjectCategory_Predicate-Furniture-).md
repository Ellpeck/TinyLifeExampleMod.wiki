#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;) Method
A helper method to check whether or not the person in the given [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo') is an item that matches the predicate ([isAllowed](#TinyLife-Actions-ActionType-IsHoldingOrPlaceableOn(TinyLife-Actions-ActionInfo_TinyLife-Objects-ObjectCategory_System-Predicate-TinyLife-Objects-Furniture-)-isAllowed 'TinyLife.Actions.ActionType.IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;).isAllowed')) and the [GetActionObject&lt;T&gt;()](./ActionInfo-GetActionObject-T-().md 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is of the required type ([goalParent](#TinyLife-Actions-ActionType-IsHoldingOrPlaceableOn(TinyLife-Actions-ActionInfo_TinyLife-Objects-ObjectCategory_System-Predicate-TinyLife-Objects-Furniture-)-goalParent 'TinyLife.Actions.ActionType.IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;).goalParent')) or if the action object itself matches the predicate.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo info, TinyLife.Objects.ObjectCategory goalParent, System.Predicate<TinyLife.Objects.Furniture> isAllowed);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsHoldingOrPlaceableOn(TinyLife-Actions-ActionInfo_TinyLife-Objects-ObjectCategory_System-Predicate-TinyLife-Objects-Furniture-)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsHoldingOrPlaceableOn(TinyLife-Actions-ActionInfo_TinyLife-Objects-ObjectCategory_System-Predicate-TinyLife-Objects-Furniture-)-goalParent'></a>
`goalParent` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The object that the required item should be a child of  
  
<a name='TinyLife-Actions-ActionType-IsHoldingOrPlaceableOn(TinyLife-Actions-ActionInfo_TinyLife-Objects-ObjectCategory_System-Predicate-TinyLife-Objects-Furniture-)-isAllowed'></a>
`isAllowed` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that checks if the given item is the one searched for  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
A result that represents the validity of the action  
