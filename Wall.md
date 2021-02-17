#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## Wall Class
A wall is an element of a [Map](./Map.md 'TinyLife.World.Map') that stops traversal and that has a [Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper') and optionally an [Opening](./Wall-Opening.md 'TinyLife.World.Wall.Opening') attached to it.  
```csharp
public class Wall : GenericDataHolder,
IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Wall  

Implements [IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')  
### Constructors
- [Wall(Microsoft.Xna.Framework.Point[])](./Wall-Wall(Point--).md 'TinyLife.World.Wall.Wall(Microsoft.Xna.Framework.Point[])')
### Fields
- [DisplayModes](./Wall-DisplayModes.md 'TinyLife.World.Wall.DisplayModes')
- [Positions](./Wall-Positions.md 'TinyLife.World.Wall.Positions')
- [Price](./Wall-Price.md 'TinyLife.World.Wall.Price')
- [Wallpapers](./Wall-Wallpapers.md 'TinyLife.World.Wall.Wallpapers')
### Properties
- [Opening](./Wall-Opening.md 'TinyLife.World.Wall.Opening')
- [Vertical](./Wall-Vertical.md 'TinyLife.World.Wall.Vertical')
### Methods
- [Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)](./Wall-Draw(Map_GameTime_SpriteBatch_Vector2).md 'TinyLife.World.Wall.Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)')
- [GetDepth(TinyLife.World.Map, float)](./Wall-GetDepth(Map_float).md 'TinyLife.World.Wall.GetDepth(TinyLife.World.Map, float)')
- [GetDisplayMode()](./Wall-GetDisplayMode().md 'TinyLife.World.Wall.GetDisplayMode()')
- [GetIndexForCamera()](./Wall-GetIndexForCamera().md 'TinyLife.World.Wall.GetIndexForCamera()')
- [GetPrice()](./Wall-GetPrice().md 'TinyLife.World.Wall.GetPrice()')
- [IsDown()](./Wall-IsDown().md 'TinyLife.World.Wall.IsDown()')
- [SetOpening(TinyLife.World.Map, TinyLife.World.Opening)](./Wall-SetOpening(Map_Opening).md 'TinyLife.World.Wall.SetOpening(TinyLife.World.Map, TinyLife.World.Opening)')
- [Validate()](./Wall-Validate().md 'TinyLife.World.Wall.Validate()')
