#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods')
## ModLoader Class
The mod loader loads [Mod](Mod 'TinyLife.Mods.Mod') instances from the [GetModsFolder()](ModLoader#TinyLife_Mods_ModLoader_GetModsFolder() 'TinyLife.Mods.ModLoader.GetModsFolder()').  
```csharp
public static class ModLoader
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ModLoader  
### Methods
<a name='TinyLife_Mods_ModLoader_GetModsFolder()'></a>
## ModLoader.GetModsFolder() Method
Returns a [System.IO.DirectoryInfo](https://docs.microsoft.com/en-us/dotnet/api/System.IO.DirectoryInfo 'System.IO.DirectoryInfo') pointing to the directory that mods should be put into and loaded from  
```csharp
public static System.IO.DirectoryInfo GetModsFolder();
```
#### Returns
[System.IO.DirectoryInfo](https://docs.microsoft.com/en-us/dotnet/api/System.IO.DirectoryInfo 'System.IO.DirectoryInfo')  
The mod directory
  
<a name='TinyLife_Mods_ModLoader_TryGetModInfo(string_TinyLife_Mods_ModInfo)'></a>
## ModLoader.TryGetModInfo(string, ModInfo) Method
This method can be used to gather a [ModInfo](ModInfo 'TinyLife.Mods.ModInfo') for a mod that is currently loaded with the given id.  
If no mod with that id is currently loaded, this method returns false and assigns null to [ModInfo](ModInfo 'TinyLife.Mods.ModInfo').  
```csharp
public static bool TryGetModInfo(string id, out TinyLife.Mods.ModInfo info);
```
#### Parameters
<a name='TinyLife_Mods_ModLoader_TryGetModInfo(string_TinyLife_Mods_ModInfo)_id'></a>
`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The id of the mod to get
  
<a name='TinyLife_Mods_ModLoader_TryGetModInfo(string_TinyLife_Mods_ModInfo)_info'></a>
`info` [ModInfo](ModInfo 'TinyLife.Mods.ModInfo')  
The info that will be returned about the mod
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the mod was found to be loaded
  
