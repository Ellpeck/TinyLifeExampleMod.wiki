#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[TextureHandler](./TextureHandler.md 'TinyLife.Utilities.TextureHandler')
## TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;) Method
Applies the game's predefined wallpaper maskings (based on [WallMode](./WallMode.md 'TinyLife.World.WallMode')) to the given wallpaper texture.  
When adding custom [Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper') types, this method should be used.  
Note that, as part of this method, the resulting texture is implicitly added onto the game's [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker').  
```csharp
public static void ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D wallpapers, int regionAmountX, int regionAmountY, System.Action<MLEM.Textures.UniformTextureAtlas> result);
```
#### Parameters
<a name='TinyLife-Utilities-TextureHandler-ApplyWallpaperMasks(Microsoft-Xna-Framework-Graphics-Texture2D_int_int_System-Action-MLEM-Textures-UniformTextureAtlas-)-wallpapers'></a>
`wallpapers` [Microsoft.Xna.Framework.Graphics.Texture2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.Texture2D 'Microsoft.Xna.Framework.Graphics.Texture2D')  
The texture to mask  
  
<a name='TinyLife-Utilities-TextureHandler-ApplyWallpaperMasks(Microsoft-Xna-Framework-Graphics-Texture2D_int_int_System-Action-MLEM-Textures-UniformTextureAtlas-)-regionAmountX'></a>
`regionAmountX` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of texture regions on the x axis  
  
<a name='TinyLife-Utilities-TextureHandler-ApplyWallpaperMasks(Microsoft-Xna-Framework-Graphics-Texture2D_int_int_System-Action-MLEM-Textures-UniformTextureAtlas-)-regionAmountY'></a>
`regionAmountY` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of texture regions on the y axis  
  
<a name='TinyLife-Utilities-TextureHandler-ApplyWallpaperMasks(Microsoft-Xna-Framework-Graphics-Texture2D_int_int_System-Action-MLEM-Textures-UniformTextureAtlas-)-result'></a>
`result` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MLEM.Textures.UniformTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.UniformTextureAtlas 'MLEM.Textures.UniformTextureAtlas')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that is called when the [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker') packed the masked texture, which yields the resulting texture atlas  
  
