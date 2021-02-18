#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## Wall Class
A wall is an element of a [Map](Map 'TinyLife.World.Map') that stops traversal and that has a [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper') and optionally an [Opening](Wall-Opening 'TinyLife.World.Wall.Opening') attached to it.  
```csharp
public class Wall : MLEM.Misc.GenericDataHolder,
TinyLife.World.IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Wall  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
- [Wall(Microsoft.Xna.Framework.Point[])](Wall-Wall(Point--) 'TinyLife.World.Wall.Wall(Microsoft.Xna.Framework.Point[])')
### Fields
- [DisplayModes](Wall-DisplayModes 'TinyLife.World.Wall.DisplayModes')
- [Positions](Wall-Positions 'TinyLife.World.Wall.Positions')
- [Price](Wall-Price 'TinyLife.World.Wall.Price')
- [Wallpapers](Wall-Wallpapers 'TinyLife.World.Wall.Wallpapers')
### Properties
- [Opening](Wall-Opening 'TinyLife.World.Wall.Opening')
- [Vertical](Wall-Vertical 'TinyLife.World.Wall.Vertical')
### Methods
- [Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)](Wall-Draw(Map_GameTime_SpriteBatch_Vector2) 'TinyLife.World.Wall.Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)')
- [GetDepth(TinyLife.World.Map, float)](Wall-GetDepth(Map_float) 'TinyLife.World.Wall.GetDepth(TinyLife.World.Map, float)')
- [GetDisplayMode()](Wall-GetDisplayMode() 'TinyLife.World.Wall.GetDisplayMode()')
- [GetIndexForCamera()](Wall-GetIndexForCamera() 'TinyLife.World.Wall.GetIndexForCamera()')
- [GetPrice()](Wall-GetPrice() 'TinyLife.World.Wall.GetPrice()')
- [IsDown()](Wall-IsDown() 'TinyLife.World.Wall.IsDown()')
- [SetOpening(TinyLife.World.Map, TinyLife.World.Opening)](Wall-SetOpening(Map_Opening) 'TinyLife.World.Wall.SetOpening(TinyLife.World.Map, TinyLife.World.Opening)')
- [Validate()](Wall-Validate() 'TinyLife.World.Wall.Validate()')
