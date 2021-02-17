#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType').[FurnitureType.TypeSettings](./FurnitureType-TypeSettings.md 'TinyLife.Objects.FurnitureType.TypeSettings')
## FurnitureType.TypeSettings.ConstructedType Field
A delegate to a [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type') that is constructed when this furniture type is instantiated using [Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)](./FurnitureType-Construct(int--_Map_Vector2_Nullable-Guid-).md 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
The type needs to have a constructor with the same signature as [Furniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](./Furniture-Furniture(Guid_FurnitureType_int--_Map_Vector2).md 'TinyLife.Objects.Furniture.Furniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)').  
If this value is null, a [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') instance will be constructed from this type if its [Reliability](./FurnitureType-TypeSettings-Reliability.md 'TinyLife.Objects.FurnitureType.TypeSettings.Reliability') is null, or a [BreakableFurniture](./BreakableFurniture.md 'TinyLife.Objects.BreakableFurniture') instance if it is non-null.  
```csharp
public Type ConstructedType;
```
#### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
