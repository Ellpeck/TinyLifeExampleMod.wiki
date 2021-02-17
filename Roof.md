#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## Roof Class
A roof is an object on a [Map](./Map.md 'TinyLife.World.Map') that is on a higher level and cannot be interacted with by people  
```csharp
public class Roof :
IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Roof  

Implements [IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')  
### Constructors
- [Roof(TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int)](./Roof-Roof(RoofType_Rectangle_Direction2_int).md 'TinyLife.World.Roof.Roof(TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int)')
### Fields
- [Area](./Roof-Area.md 'TinyLife.World.Roof.Area')
- [Color](./Roof-Color.md 'TinyLife.World.Roof.Color')
- [Type](./Roof-Type.md 'TinyLife.World.Roof.Type')
- [Wallpaper](./Roof-Wallpaper.md 'TinyLife.World.Roof.Wallpaper')
### Properties
- [Rotation](./Roof-Rotation.md 'TinyLife.World.Roof.Rotation')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float)](./Roof-Draw(GameTime_SpriteBatch_Map_RoofType_Rectangle_Direction2_int_Wallpaper_float).md 'TinyLife.World.Roof.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float)')
- [DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, TinyLife.World.RoofType, int, float)](./Roof-DrawUi(SpriteBatch_Element_RoofType_int_float).md 'TinyLife.World.Roof.DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, TinyLife.World.RoofType, int, float)')
- [GenerateRoof(TinyLife.World.Room)](./Roof-GenerateRoof(Room).md 'TinyLife.World.Roof.GenerateRoof(TinyLife.World.Room)')
- [GetPrice()](./Roof-GetPrice().md 'TinyLife.World.Roof.GetPrice()')
- [GetPriceByType(TinyLife.World.RoofType)](./Roof-GetPriceByType(RoofType).md 'TinyLife.World.Roof.GetPriceByType(TinyLife.World.RoofType)')
