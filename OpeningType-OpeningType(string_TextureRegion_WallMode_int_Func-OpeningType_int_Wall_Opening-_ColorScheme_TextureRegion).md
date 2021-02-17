#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[OpeningType](./OpeningType.md 'TinyLife.World.OpeningType')
## OpeningType(string, MLEM.Textures.TextureRegion, TinyLife.World.WallMode, int, System.Func&lt;TinyLife.World.OpeningType,int,TinyLife.World.Wall,TinyLife.World.Opening&gt;, TinyLife.Utilities.ColorScheme, MLEM.Textures.TextureRegion) Constructor
Creates a new opening type with the given settings  
```csharp
public OpeningType(string name, MLEM.Textures.TextureRegion textureRegion, TinyLife.World.WallMode wallMode, int price, System.Func<TinyLife.World.OpeningType,int,TinyLife.World.Wall,TinyLife.World.Opening> construct, TinyLife.Utilities.ColorScheme colorScheme, MLEM.Textures.TextureRegion icon=null);
```
#### Parameters
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-textureRegion'></a>
`textureRegion` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture to use for rendering  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-wallMode'></a>
`wallMode` [WallMode](./WallMode.md 'TinyLife.World.WallMode')  
The wall mode  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-construct'></a>
`construct` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[OpeningType](./OpeningType.md 'TinyLife.World.OpeningType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[Wall](./Wall.md 'TinyLife.World.Wall')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[Opening](./Opening.md 'TinyLife.World.Opening')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
The function that is used for constructing an [Opening](./Opening.md 'TinyLife.World.Opening') from this opening type  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-colorScheme'></a>
`colorScheme` [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme')  
The color scheme for this opening  
  
<a name='TinyLife-World-OpeningType-OpeningType(string_MLEM-Textures-TextureRegion_TinyLife-World-WallMode_int_System-Func-TinyLife-World-OpeningType_int_TinyLife-World-Wall_TinyLife-World-Opening-_TinyLife-Utilities-ColorScheme_MLEM-Textures-TextureRegion)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object  
  
