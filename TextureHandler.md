#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife_Utilities 'TinyLife.Utilities')
## TextureHandler Class
The texture handler stores data for the game's textures, including all of the game's internal textures and various utility methods.  
It also stores the game's [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker') which is used to pack all textures into a big texture for performance.  
```csharp
public static class TextureHandler
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TextureHandler  
### Methods
<a name='TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_)'></a>
## TextureHandler.ApplyWallpaperMasks(Texture2D, int, int, Action&lt;UniformTextureAtlas&gt;) Method
Applies the game's predefined wallpaper maskings (based on [WallMode](WallMode 'TinyLife.World.WallMode')) to the given wallpaper texture.  
When adding custom [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper') types, this method should be used.  
Note that, as part of this method, the resulting texture is implicitly added onto the game's [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker').  
```csharp
public static void ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D wallpapers, int regionAmountX, int regionAmountY, System.Action<MLEM.Textures.UniformTextureAtlas> result);
```
#### Parameters
<a name='TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_)_wallpapers'></a>
`wallpapers` [Microsoft.Xna.Framework.Graphics.Texture2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.Texture2D 'Microsoft.Xna.Framework.Graphics.Texture2D')  
The texture to mask
  
<a name='TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_)_regionAmountX'></a>
`regionAmountX` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of texture regions on the x axis
  
<a name='TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_)_regionAmountY'></a>
`regionAmountY` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of texture regions on the y axis
  
<a name='TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_)_result'></a>
`result` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MLEM.Textures.UniformTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.UniformTextureAtlas 'MLEM.Textures.UniformTextureAtlas')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that is called when the [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker') packed the masked texture, which yields the resulting texture atlas
  
  
