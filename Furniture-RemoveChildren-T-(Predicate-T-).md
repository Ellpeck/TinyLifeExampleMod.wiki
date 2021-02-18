#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Furniture](Furniture 'TinyLife.Objects.Furniture')
## Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;) Method
Removes all of the children from this furniture that match the given predicate.  
Children are all furnitures in the world that have their [ParentFurniture](Furniture-ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') set to this furniture instance.  
```csharp
public System.Collections.Generic.IEnumerable<T> RemoveChildren<T>(System.Predicate<T> predicate=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T'></a>
`T`  
The type of children to remove  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-predicate'></a>
`predicate` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[T](#TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
The predicate to check children against. If null, all children will be removed.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The children that were removed from this furniture  
