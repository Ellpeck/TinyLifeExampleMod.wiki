#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## CornerFurniture Class
Corner furniture is furniture like [TinyLife.Objects.FurnitureType.SimpleCounter](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleCounter 'TinyLife.Objects.FurnitureType.SimpleCounter') and [TinyLife.Objects.FurnitureType.Hedge](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Hedge 'TinyLife.Objects.FurnitureType.Hedge') that automatically connect to their neighbors  
```csharp
public class CornerFurniture : Furniture
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') &#129106; [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') &#129106; CornerFurniture  

Derived  
&#8627; [CornerFurniture.Counter](./CornerFurniture-Counter.md 'TinyLife.Objects.CornerFurniture.Counter')  
### Constructors
- [CornerFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](./CornerFurniture-CornerFurniture(Guid_FurnitureType_int--_Map_Vector2).md 'TinyLife.Objects.CornerFurniture.CornerFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](./CornerFurniture-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool).md 'TinyLife.Objects.CornerFurniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)')
- [OnNeighborChanged(TinyLife.Objects.Furniture)](./CornerFurniture-OnNeighborChanged(Furniture).md 'TinyLife.Objects.CornerFurniture.OnNeighborChanged(TinyLife.Objects.Furniture)')
- [ShouldConnectTo(TinyLife.Objects.Furniture)](./CornerFurniture-ShouldConnectTo(Furniture).md 'TinyLife.Objects.CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture)')
- [Validate()](./CornerFurniture-Validate().md 'TinyLife.Objects.CornerFurniture.Validate()')
