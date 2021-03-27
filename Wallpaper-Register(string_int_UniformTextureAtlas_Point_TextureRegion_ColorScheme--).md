#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')
## Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[]) Method
Creates and registers a new wallpaper with the given settings.  
Note that the [texture](#TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-texture 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[]).texture') should be one generated using [ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)](TextureHandler-ApplyWallpaperMasks(Texture2D_int_int_Action-UniformTextureAtlas-) 'TinyLife.Utilities.TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)'), as otherwise, graphical issues will occur.  
```csharp
public static void Register(string name, int price, MLEM.Textures.UniformTextureAtlas texture, Microsoft.Xna.Framework.Point textureRegion, MLEM.Textures.TextureRegion icon=null, params TinyLife.Utilities.ColorScheme[] colors);
```
#### Parameters
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the wallpaper type  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price of a single wallpaper of this type  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-texture'></a>
`texture` [MLEM.Textures.UniformTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.UniformTextureAtlas 'MLEM.Textures.UniformTextureAtlas')  
The texture that this wallpaper should use. This needs to have been generated using [ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)](TextureHandler-ApplyWallpaperMasks(Texture2D_int_int_Action-UniformTextureAtlas-) 'TinyLife.Utilities.TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)').  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-textureRegion'></a>
`textureRegion` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The top left texture region of this wallpaper (on the original texture, not the mask)  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object  
  
<a name='TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-colors'></a>
`colors` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The color schemes for each layer of the wallpaper. If there is more than one entry, additional layers will automatically be gathered to the right of the passed [textureRegion](#TinyLife-World-Wallpaper-Register(string_int_MLEM-Textures-UniformTextureAtlas_Microsoft-Xna-Framework-Point_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme--)-textureRegion 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[]).textureRegion').  
  
