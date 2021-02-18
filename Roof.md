#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## Roof Class
A roof is an object on a [Map](Map 'TinyLife.World.Map') that is on a higher level and cannot be interacted with by people  
```csharp
public class Roof :
TinyLife.World.IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Roof  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
- [Roof(TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int)](Roof-Roof(RoofType_Rectangle_Direction2_int) 'TinyLife.World.Roof.Roof(TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int)')
### Fields
- [Area](Roof-Area 'TinyLife.World.Roof.Area')
- [Color](Roof-Color 'TinyLife.World.Roof.Color')
- [Type](Roof-Type 'TinyLife.World.Roof.Type')
- [Wallpaper](Roof-Wallpaper 'TinyLife.World.Roof.Wallpaper')
### Properties
- [Rotation](Roof-Rotation 'TinyLife.World.Roof.Rotation')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float)](Roof-Draw(GameTime_SpriteBatch_Map_RoofType_Rectangle_Direction2_int_Wallpaper_float) 'TinyLife.World.Roof.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float)')
- [DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, TinyLife.World.RoofType, int, float)](Roof-DrawUi(SpriteBatch_Element_RoofType_int_float) 'TinyLife.World.Roof.DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, TinyLife.World.RoofType, int, float)')
- [GenerateRoof(TinyLife.World.Room)](Roof-GenerateRoof(Room) 'TinyLife.World.Roof.GenerateRoof(TinyLife.World.Room)')
- [GetPrice()](Roof-GetPrice() 'TinyLife.World.Roof.GetPrice()')
- [GetPriceByType(TinyLife.World.RoofType)](Roof-GetPriceByType(RoofType) 'TinyLife.World.Roof.GetPriceByType(TinyLife.World.RoofType)')
