#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills').[FoodType](./FoodType.md 'TinyLife.Skills.FoodType')
## FoodType.Texture Field
This food type's texture region.  
The texture is loaded from the [GetCustomFurnitureTextures()](./Mod-GetCustomFurnitureTextures().md 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') as "Food[Name](./FoodType-Name.md 'TinyLife.Skills.FoodType.Name')"  
Since the plate will automatically be rendered below this food type, the texture only needs to contain the dish itself.  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
