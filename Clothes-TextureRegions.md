#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Clothes](./Clothes.md 'TinyLife.Objects.Clothes')
## Clothes.TextureRegions Field
The [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') that this clothes item uses in the world.  
The texture region specified in the constructor only needs to cover the top left animation frame of the [Person](./Person.md 'TinyLife.Objects.Person'), any remaining frames will automatically be gathered.  
Multiple layers will be gathered if [Colors](./Clothes-Colors.md 'TinyLife.Objects.Clothes.Colors') has multiple entries. Each new layer will be gathered to the right of the passed region's area.  
```csharp
public readonly TextureRegion[] TextureRegions;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
