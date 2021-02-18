#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## Painting Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TinyLife.Objects.FurnitureType.TypeSettings)](FurnitureType-Register(TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class Painting : TinyLife.Objects.Furniture
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; Painting  
### Constructors
- [Painting(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](Painting-Painting(Guid_FurnitureType_int--_Map_Vector2) 'TinyLife.Objects.Painting.Painting(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Creator](Painting-Creator 'TinyLife.Objects.Painting.Creator')
- [PaintingType](Painting-PaintingType 'TinyLife.Objects.Painting.PaintingType')
- [Progress](Painting-Progress 'TinyLife.Objects.Painting.Progress')
- [Quality](Painting-Quality 'TinyLife.Objects.Painting.Quality')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](Painting-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool) 'TinyLife.Objects.Painting.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)')
- [GetHoverInfo()](Painting-GetHoverInfo() 'TinyLife.Objects.Painting.GetHoverInfo()')
- [Validate()](Painting-Validate() 'TinyLife.Objects.Painting.Validate()')
