#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
## ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory) Method
Returns a set of objects of the given type [T](#TinyLife-Actions-ActionInfo-GetInvolvedObjects-T-(TinyLife-Objects-ObjectCategory)-T 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory).T') that match the given [category](#TinyLife-Actions-ActionInfo-GetInvolvedObjects-T-(TinyLife-Objects-ObjectCategory)-category 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory).category').  
The objects considered are the [ActionObject](ActionInfo-ActionObject 'TinyLife.Actions.ActionInfo.ActionObject'), the [Person](ActionInfo-Person 'TinyLife.Actions.ActionInfo.Person')'s [GetHeldObject&lt;T&gt;()](Person-GetHeldObject-T-() 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()') and the auxiliary objects added using [AddAuxiliaryObject(TinyLife.Objects.MapObject)](ActionInfo-AddAuxiliaryObject(MapObject) 'TinyLife.Actions.ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject)').  
```csharp
public System.Collections.Generic.IEnumerable<T> GetInvolvedObjects<T>(TinyLife.Objects.ObjectCategory category=TinyLife.Objects.ObjectCategory.Nothing)
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife-Actions-ActionInfo-GetInvolvedObjects-T-(TinyLife-Objects-ObjectCategory)-T'></a>
`T`  
The type that the objects returned should have  

Constraints [MapObject](MapObject 'TinyLife.Objects.MapObject')  
  
#### Parameters
<a name='TinyLife-Actions-ActionInfo-GetInvolvedObjects-T-(TinyLife-Objects-ObjectCategory)-category'></a>
`category` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the objects should have. Defaults to Nothing, meaning all categories are considered.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-Actions-ActionInfo-GetInvolvedObjects-T-(TinyLife-Objects-ObjectCategory)-T 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of objects that match the above criteria  
