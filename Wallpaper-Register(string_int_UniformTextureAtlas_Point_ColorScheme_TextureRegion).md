#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper')
## Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, TinyLife.Utilities.ColorScheme, MLEM.Textures.TextureRegion) Method
Creates and registers a new wallpaper with the given settings.  
Note that the [texture](#TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-texture 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, TinyLife.Utilities.ColorScheme, MLEM.Textures.TextureRegion).texture') should be one generated using [ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)](./TextureHandler-ApplyWallpaperMasks(Texture2D_int_int_Action-UniformTextureAtlas-).md 'TinyLife.Utilities.TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)'), as otherwise, graphical issues will occur.  
```csharp
public static void Register(string name, int price, MLEM.Textures.UniformTextureAtlas texture, Microsoft.Xna.Framework.Point textureRegion, TinyLife.Utilities.ColorScheme colors, MLEM.Textures.TextureRegion icon=null);
```
#### Parameters
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the wallpaper type  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price of a single wallpaper of this type  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-texture'></a>
`texture` [MLEM.Textures.UniformTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.UniformTextureAtlas 'MLEM.Textures.UniformTextureAtlas')  
The texture that this wallpaper should use. This needs to have been generated using [ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)](./TextureHandler-ApplyWallpaperMasks(Texture2D_int_int_Action-UniformTextureAtlas-).md 'TinyLife.Utilities.TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)').  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-textureRegion'></a>
`textureRegion` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The top left texture region of this wallpaper (on the original texture, not the mask)  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-colors'></a>
`colors` [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme')  
The color scheme of the wallpaper  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object  
  
