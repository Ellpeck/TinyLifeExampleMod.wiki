#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife-Utilities 'TinyLife.Utilities').[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')
## ColorScheme.Load(MLEM.Textures.TextureRegion) Method
Loads a color scheme from the given texture region.  
Each pixel on the texture region is evaluated and any pixels with an alpha value greater than zero are added to the color scheme.  
```csharp
public static TinyLife.Utilities.ColorScheme Load(MLEM.Textures.TextureRegion region);
```
#### Parameters
<a name='TinyLife-Utilities-ColorScheme-Load(MLEM-Textures-TextureRegion)-region'></a>
`region` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region to turn into a color scheme  
  
#### Returns
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
A color scheme with the colors from the texture region  
