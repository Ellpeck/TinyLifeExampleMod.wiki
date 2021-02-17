#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Tile](./Tile.md 'TinyLife.World.Tile')
## Tile.Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme, float, bool, bool, MLEM.Textures.TextureRegion) Method
Registers a new tile with the given settings  
```csharp
public static void Register(string name, int price, MLEM.Textures.TextureRegion textureRegion, TinyLife.Utilities.ColorScheme colors, float pathCostModifier=1f, bool canBuy=true, bool natural=false, MLEM.Textures.TextureRegion icon=null);
```
#### Parameters
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that the tile should have  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The tile's price  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-textureRegion'></a>
`textureRegion` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region that this tile should use for rendering  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-colors'></a>
`colors` [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme')  
The color scheme that this tile should have  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-pathCostModifier'></a>
`pathCostModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The path cost modifier, >= 1, that this tile should have  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-canBuy'></a>
`canBuy` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the tile can be bought in the tile tool  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-natural'></a>
`natural` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the tile is considered natural ground  
  
<a name='TinyLife-World-Tile-Register(string_int_MLEM-Textures-TextureRegion_TinyLife-Utilities-ColorScheme_float_bool_bool_MLEM-Textures-TextureRegion)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object  
  
