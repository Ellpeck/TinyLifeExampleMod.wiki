#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')
## ObjectSpot.GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool) Method
Returns the [Furniture](Furniture 'TinyLife.Objects.Furniture') objects that are currently slotted into this spot  
```csharp
public System.Collections.Generic.IEnumerable<T> GetContents<T>(TinyLife.Objects.Furniture furniture, bool includeGroup=false)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Objects-ObjectSpot-GetContents-T-(TinyLife-Objects-Furniture_bool)-T'></a>
`T`  
The type the child furnitures are expected to be  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Objects-ObjectSpot-GetContents-T-(TinyLife-Objects-Furniture_bool)-furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture that this spot belongs to  
  
<a name='TinyLife-Objects-ObjectSpot-GetContents-T-(TinyLife-Objects-Furniture_bool)-includeGroup'></a>
`includeGroup` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to include other object spots that have at least one of the same [Group](AbstractSpot-Group 'TinyLife.Objects.AbstractSpot.Group')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-Objects-ObjectSpot-GetContents-T-(TinyLife-Objects-Furniture_bool)-T 'TinyLife.Objects.ObjectSpot.GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of children of this spot, or an empty set if there are none  
