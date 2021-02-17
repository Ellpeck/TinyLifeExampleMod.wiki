#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType').[FurnitureType.TypeSettings](./FurnitureType-TypeSettings.md 'TinyLife.Objects.FurnitureType.TypeSettings')
## FurnitureType.TypeSettings.Reliability Field
The reliability of this furniture item, which should be a value between 1 and 10.  
This value defaults to null, menaing this object is non-breakable.  
Note that, if this value is non-null, [Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)](./FurnitureType-Construct(int--_Map_Vector2_Nullable-Guid-).md 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') will construct a [BreakableFurniture](./BreakableFurniture.md 'TinyLife.Objects.BreakableFurniture') by default.  
```csharp
public Nullable<int> Reliability;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
