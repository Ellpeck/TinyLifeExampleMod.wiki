#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Clothes](./Clothes.md 'TinyLife.Objects.Clothes')
## Clothes(string, TinyLife.Objects.ClothesLayer, MLEM.Textures.TextureRegion, float, MLEM.Textures.TextureRegion, bool, TinyLife.Utilities.ColorScheme[]) Constructor
Creates a new clothes item with the given data  
```csharp
public Clothes(string name, TinyLife.Objects.ClothesLayer layer, MLEM.Textures.TextureRegion region, float price, MLEM.Textures.TextureRegion icon=null, bool nonBuyable=false, params TinyLife.Utilities.ColorScheme[] colors);
```
#### Parameters
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this clothes item  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-layer'></a>
`layer` [ClothesLayer](./ClothesLayer.md 'TinyLife.Objects.ClothesLayer')  
The [ClothesLayer](./ClothesLayer.md 'TinyLife.Objects.ClothesLayer') that this clothes item should render on  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-region'></a>
`region` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The top left (standing frame 1) [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') that this clothes item uses in the world  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-price'></a>
`price` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price of this piece of clothing  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The character creator icon for this object, which represents the category / theme / mod that it comes from  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-nonBuyable'></a>
`nonBuyable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this item should be unable to be bought in the character creator  
  
<a name='TinyLife-Objects-Clothes-Clothes(string_TinyLife-Objects-ClothesLayer_MLEM-Textures-TextureRegion_float_MLEM-Textures-TextureRegion_bool_TinyLife-Utilities-ColorScheme--)-colors'></a>
`colors` [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme') that this clothes item can have its colors selected from  
  
