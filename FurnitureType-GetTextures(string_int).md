#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.GetTextures(string, int) Method
Create a dictionary of textures for all [MLEM.Misc.Direction2Helper.Adjacent](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2Helper.Adjacent 'MLEM.Misc.Direction2Helper.Adjacent') directions that have a texture registered for them.  
Textures are gathered using [GetCustomFurnitureTextures()](./Mod-GetCustomFurnitureTextures().md 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()'), and textures need to be suffixed with the direction's string to be recognized.  
This method is used for furniture of all kinds.  
```csharp
public static System.Collections.Generic.Dictionary<MLEM.Misc.Direction2,MLEM.Textures.TextureRegion[]> GetTextures(string name, int amount=1);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-GetTextures(string_int)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to load  
  
<a name='TinyLife-Objects-FurnitureType-GetTextures(string_int)-amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of layers the texture has  
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
A dictionary of directions to texture layers  
