#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.GetFreeObjectSpot(TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;) Method
Returns the first free [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot') on this furniture.  
Free, in this case, is any object spot that isn't already occupied by a different furniture.  
```csharp
public TinyLife.Objects.ObjectSpot GetFreeObjectSpot(TinyLife.Objects.FurnitureType type, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetFreeObjectSpot(TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-)-type'></a>
`type` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The furniture type to find a free object spot for  
  
<a name='TinyLife-Objects-Furniture-GetFreeObjectSpot(TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot should be closest too. If null, no position will be preferred. Defaults to null.  
  
#### Returns
[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
A free object spot, or null if there is none  
