#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## FurnitureType Class
A furniture type is basically a blueprint for [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') objects.  
Each furniture type can create a furniture instance and the type's data will be transferred to the instance.  
Furniture types are automatically listed in the [FurnitureTool](./FurnitureTool.md 'TinyLife.Tools.FurnitureTool') if registered using [Register(TinyLife.Objects.FurnitureType.TypeSettings)](./FurnitureType-Register(TypeSettings).md 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class FurnitureType : GenericDataHolder,
IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; FurnitureType  

Implements [IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')  
### Fields
- [Textures](./FurnitureType-Textures.md 'TinyLife.Objects.FurnitureType.Textures')
- [Types](./FurnitureType-Types.md 'TinyLife.Objects.FurnitureType.Types')
### Properties
- [ReferenceTexture](./FurnitureType-ReferenceTexture.md 'TinyLife.Objects.FurnitureType.ReferenceTexture')
- [Rotations](./FurnitureType-Rotations.md 'TinyLife.Objects.FurnitureType.Rotations')
- [Settings](./FurnitureType-Settings.md 'TinyLife.Objects.FurnitureType.Settings')
### Methods
- [AreWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2)](./FurnitureType-AreWallsInTheWay(Map_Vector2_Direction2).md 'TinyLife.Objects.FurnitureType.AreWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2)')
- [Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)](./FurnitureType-Construct(int--_Map_Vector2_Nullable-Guid-).md 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)')
- [DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool, bool, bool)](./FurnitureType-DrawColumns(Map_Vector2_Direction2_SpriteBatch_Vector2_TextureRegion_Color_float_Point_bool_Furniture_ObjectSpot_float_bool_bool_bool).md 'TinyLife.Objects.FurnitureType.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool, bool, bool)')
- [DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool)](./FurnitureType-DrawLayers(Map_Vector2_SpriteBatch_Vector2_Direction2_TextureRegion--_int--_float_bool_Furniture_ObjectSpot_Nullable-Color-_float_bool).md 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool)')
- [GetBestRotation(MLEM.Misc.Direction2)](./FurnitureType-GetBestRotation(Direction2).md 'TinyLife.Objects.FurnitureType.GetBestRotation(MLEM.Misc.Direction2)')
- [GetColumns(MLEM.Misc.Direction2)](./FurnitureType-GetColumns(Direction2).md 'TinyLife.Objects.FurnitureType.GetColumns(MLEM.Misc.Direction2)')
- [GetCoveredTiles(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point)](./FurnitureType-GetCoveredTiles(Vector2_Point).md 'TinyLife.Objects.FurnitureType.GetCoveredTiles(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point)')
- [GetPrice()](./FurnitureType-GetPrice().md 'TinyLife.Objects.FurnitureType.GetPrice()')
- [GetSize(MLEM.Misc.Direction2)](./FurnitureType-GetSize(Direction2).md 'TinyLife.Objects.FurnitureType.GetSize(MLEM.Misc.Direction2)')
- [GetTexture(string)](./FurnitureType-GetTexture(string).md 'TinyLife.Objects.FurnitureType.GetTexture(string)')
- [GetTextures(string, int)](./FurnitureType-GetTextures(string_int).md 'TinyLife.Objects.FurnitureType.GetTextures(string, int)')
- [GetWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2)](./FurnitureType-GetWallsInTheWay(Map_Vector2_Direction2).md 'TinyLife.Objects.FurnitureType.GetWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2)')
- [HasCategory(TinyLife.Objects.ObjectCategory)](./FurnitureType-HasCategory(ObjectCategory).md 'TinyLife.Objects.FurnitureType.HasCategory(TinyLife.Objects.ObjectCategory)')
- [Register(TinyLife.Objects.FurnitureType.TypeSettings)](./FurnitureType-Register(TypeSettings).md 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)')
- [SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float)](./FurnitureType-SlotIntoActionSpot(Vector2_Direction2_float_int_Vector2_float).md 'TinyLife.Objects.FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float)')
- [SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point)](./FurnitureType-SlotIntoObjectSpot(Furniture_ObjectSpot_Point_Vector2_Point).md 'TinyLife.Objects.FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point)')
