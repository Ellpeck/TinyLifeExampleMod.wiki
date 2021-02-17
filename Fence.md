#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## Fence Class
A fence is a furniture used by things like [TinyLife.Objects.FurnitureType.CountryFence](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CountryFence 'TinyLife.Objects.FurnitureType.CountryFence') that auto-connects similarly to [CornerFurniture](./CornerFurniture.md 'TinyLife.Objects.CornerFurniture'), but by actually adding additional connection textures onto the regular object textures  
```csharp
public class Fence : Furniture
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') &#129106; [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') &#129106; Fence  
### Constructors
- [Fence(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](./Fence-Fence(Guid_FurnitureType_int--_Map_Vector2).md 'TinyLife.Objects.Fence.Fence(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](./Fence-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool).md 'TinyLife.Objects.Fence.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)')
- [OnNeighborChanged(TinyLife.Objects.Furniture)](./Fence-OnNeighborChanged(Furniture).md 'TinyLife.Objects.Fence.OnNeighborChanged(TinyLife.Objects.Furniture)')
- [ShouldConnectTo(TinyLife.Objects.Furniture)](./Fence-ShouldConnectTo(Furniture).md 'TinyLife.Objects.Fence.ShouldConnectTo(TinyLife.Objects.Furniture)')
- [Validate()](./Fence-Validate().md 'TinyLife.Objects.Fence.Validate()')
