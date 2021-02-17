#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.GetChildren&lt;T&gt;() Method
Returns a list of all of the children of this furniture.  
Children are all furnitures in the world that have their [ParentFurniture](./Furniture-ParentFurniture.md 'TinyLife.Objects.Furniture.ParentFurniture') set to this furniture instance.  
```csharp
public System.Collections.Generic.IEnumerable<T> GetChildren<T>();
```
#### Type parameters
<a name='TinyLife-Objects-Furniture-GetChildren-T-()-T'></a>
`T`  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-Objects-Furniture-GetChildren-T-()-T 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;().T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of this furniture's children  
