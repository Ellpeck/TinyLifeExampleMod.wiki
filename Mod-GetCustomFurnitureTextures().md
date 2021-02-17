#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[Mod](./Mod.md 'TinyLife.Mods.Mod')
## Mod.GetCustomFurnitureTextures() Method
Return a list of paths (relative to this mod's Content directory) to textures that contain the texture regions used by this mod's custom [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')s.  
Note that the furniture texture needs to have an associated [MLEM.Data.DataTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DataTextureAtlas 'MLEM.Data.DataTextureAtlas') file in the same location, but with the .atlas file extension.  
By default, an empty [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') is returned.  
```csharp
public virtual System.Collections.Generic.IEnumerable<string> GetCustomFurnitureTextures();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The custom data texture atlases for this mod's furniture  
