#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[ModLoader](./ModLoader.md 'TinyLife.Mods.ModLoader')
## ModLoader.TryGetModInfo(string, TinyLife.Mods.ModInfo) Method
This method can be used to gather a [ModInfo](./ModInfo.md 'TinyLife.Mods.ModInfo') for a mod that is currently loaded with the given id.  
If no mod with that id is currently loaded, this method returns false and assigns null to [ModInfo](./ModInfo.md 'TinyLife.Mods.ModInfo').  
```csharp
public static bool TryGetModInfo(string id, out TinyLife.Mods.ModInfo info);
```
#### Parameters
<a name='TinyLife-Mods-ModLoader-TryGetModInfo(string_TinyLife-Mods-ModInfo)-id'></a>
`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The id of the mod to get  
  
<a name='TinyLife-Mods-ModLoader-TryGetModInfo(string_TinyLife-Mods-ModInfo)-info'></a>
`info` [ModInfo](./ModInfo.md 'TinyLife.Mods.ModInfo')  
The info that will be returned about the mod  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the mod was found to be loaded  
