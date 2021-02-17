#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, bool) Method
Draws this map and all of its objects.  
Note that drawing in this manner uses multiple [Microsoft.Xna.Framework.Graphics.RenderTarget2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.RenderTarget2D 'Microsoft.Xna.Framework.Graphics.RenderTarget2D') objects, for things like the ground and the lightmaps.  
```csharp
public void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, bool selectionMode);
```
#### Parameters
<a name='TinyLife-World-Map-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_bool)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time  
  
<a name='TinyLife-World-Map-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_bool)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing  
  
<a name='TinyLife-World-Map-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_bool)-selectionMode'></a>
`selectionMode` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we're drawing in selection mode ("ShowSelectionEffect" cheat displays this mode)  
  
