#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Roof](./Roof.md 'TinyLife.World.Roof')
## Roof.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, TinyLife.World.RoofType, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float) Method
Draws the given [Roof](./Roof.md 'TinyLife.World.Roof') in world space  
```csharp
public static void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, TinyLife.World.Map map, TinyLife.World.RoofType type, Microsoft.Xna.Framework.Rectangle area, MLEM.Misc.Direction2 rotation, int colorIndex, TinyLife.World.Wallpaper wallpaper, float depthOffset=0f);
```
#### Parameters
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map to draw on  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-type'></a>
`type` [RoofType](./RoofType.md 'TinyLife.World.RoofType')  
The type of roof to draw  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area the roof covers  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The roof's rotation  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-colorIndex'></a>
`colorIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark')  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-wallpaper'></a>
`wallpaper` [Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper')  
The wallpaper applied to the roof  
  
<a name='TinyLife-World-Roof-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_TinyLife-World-Map_TinyLife-World-RoofType_Microsoft-Xna-Framework-Rectangle_MLEM-Misc-Direction2_int_TinyLife-World-Wallpaper_float)-depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The value that should be added to the depth of this roof  
  
