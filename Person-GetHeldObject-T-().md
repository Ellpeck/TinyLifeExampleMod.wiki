#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.GetHeldObject&lt;T&gt;() Method
Returns the [Furniture](Furniture 'TinyLife.Objects.Furniture') that this person is currently holding in their hands.  
Note that, if the held object is not of the required type [T](#TinyLife-Objects-Person-GetHeldObject-T-()-T 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;().T'), null is returned.  
```csharp
public T GetHeldObject<T>()
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Objects-Person-GetHeldObject-T-()-T'></a>
`T`  
The type that the held furniture is expected to have  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Returns
[T](#TinyLife-Objects-Person-GetHeldObject-T-()-T 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;().T')  
The held furniture  
