#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
## ActionInfo.GetActionObject&lt;T&gt;() Method
Returns the object that this action is related to, or null if there is none or the object isn't of the given type.  
```csharp
public T GetActionObject<T>()
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife-Actions-ActionInfo-GetActionObject-T-()-T'></a>
`T`  
The type that the action object is expected to be of  

Constraints [MapObject](MapObject 'TinyLife.Objects.MapObject')  
  
#### Returns
[T](#TinyLife-Actions-ActionInfo-GetActionObject-T-()-T 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;().T')  
The action object, or null if there is none or the type does not match  
