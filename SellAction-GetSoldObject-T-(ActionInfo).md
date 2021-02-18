#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[SellAction](SellAction 'TinyLife.Actions.SellAction')
## SellAction.GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo) Method
A helper method that returns the object that is being sold.  
This method returns the action object or the person's held object.  
```csharp
public static T GetSoldObject<T>(TinyLife.Actions.ActionInfo info)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Actions-SellAction-GetSoldObject-T-(TinyLife-Actions-ActionInfo)-T'></a>
`T`  
The type that the object is expected to be  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Actions-SellAction-GetSoldObject-T-(TinyLife-Actions-ActionInfo)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
#### Returns
[T](#TinyLife-Actions-SellAction-GetSoldObject-T-(TinyLife-Actions-ActionInfo)-T 'TinyLife.Actions.SellAction.GetSoldObject&lt;T&gt;(TinyLife.Actions.ActionInfo).T')  
The object, or null if there is none or it doesn't match the type  
