#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.GetTexture(string) Method
Returns a [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') with the given name, based on all of the textures in the base game and all [GetCustomFurnitureTextures()](./Mod-GetCustomFurnitureTextures().md 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') textures.  
```csharp
public static MLEM.Textures.TextureRegion GetTexture(string name);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-GetTexture(string)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to get  
  
#### Returns
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
A texture region with the given name, or null if there is none  
