#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;) Method
Removes all of the children from this furniture that match the given predicate.  
Children are all furnitures in the world that have their [ParentFurniture](./Furniture-ParentFurniture.md 'TinyLife.Objects.Furniture.ParentFurniture') set to this furniture instance.  
```csharp
public System.Collections.Generic.IEnumerable<T> RemoveChildren<T>(System.Predicate<T> predicate=null);
```
#### Type parameters
<a name='TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T'></a>
`T`  
The type of children to remove  
  
#### Parameters
<a name='TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-predicate'></a>
`predicate` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[T](#TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
The predicate to check children against. If null, all children will be removed.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-Objects-Furniture-RemoveChildren-T-(System-Predicate-T-)-T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The children that were removed from this furniture  
