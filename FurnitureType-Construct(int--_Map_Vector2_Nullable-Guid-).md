#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;) Method
Constructs a new [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') object from this furniture type  
```csharp
public TinyLife.Objects.Furniture Construct(int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-Construct(int--_TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_System-Nullable-System-Guid-)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices of the colors that the furniture should have  
  
<a name='TinyLife-Objects-FurnitureType-Construct(int--_TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_System-Nullable-System-Guid-)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map that the furniture should be added to  
  
<a name='TinyLife-Objects-FurnitureType-Construct(int--_TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_System-Nullable-System-Guid-)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have  
  
<a name='TinyLife-Objects-FurnitureType-Construct(int--_TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_System-Nullable-System-Guid-)-id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the furniture should have, or a random one by defualt  
  
#### Returns
[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
A new furniture instance of this type  
