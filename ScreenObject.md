#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## ScreenObject Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TinyLife.Objects.FurnitureType.TypeSettings)](FurnitureType-Register(TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class ScreenObject : TinyLife.Objects.BreakableFurniture
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') &#129106; ScreenObject  
### Constructors
- [ScreenObject(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](ScreenObject-ScreenObject(Guid_FurnitureType_int--_Map_Vector2) 'TinyLife.Objects.ScreenObject.ScreenObject(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [ScreenContent](ScreenObject-ScreenContent 'TinyLife.Objects.ScreenObject.ScreenContent')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](ScreenObject-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool) 'TinyLife.Objects.ScreenObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](ScreenObject-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Objects.ScreenObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
