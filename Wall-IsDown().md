#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Wall](./Wall.md 'TinyLife.World.Wall')
## Wall.IsDown() Method
Returns whether this wall should be rendered with a lower height than its actual height.  
If this value returns true, [Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)](./Wall-Draw(Map_GameTime_SpriteBatch_Vector2).md 'TinyLife.World.Wall.Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)') only draws the first 5 or so pixels of the wall to allow for a simple view of what is behind the wall.  
This value is based on the lot visibility, the [WallMode](./Options-WallMode.md 'TinyLife.Options.WallMode') and more.  
```csharp
public bool IsDown();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall should be rendered down  
