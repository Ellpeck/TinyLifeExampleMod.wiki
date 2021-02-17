#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[Mod](./Mod.md 'TinyLife.Mods.Mod')
## Mod.Initialize(ExtremelySimpleLogger.Logger, MLEM.Data.Content.RawContentManager, MLEM.Data.RuntimeTexturePacker) Method
Initialize the data for this mod, including textures, sounds and other data.  
The [MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager') is a variation of MonoGame's [Microsoft.Xna.Framework.Content.ContentManager](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Content.ContentManager 'Microsoft.Xna.Framework.Content.ContentManager') and should be used to load mod content.  
```csharp
public abstract void Initialize(ExtremelySimpleLogger.Logger logger, MLEM.Data.Content.RawContentManager content, MLEM.Data.RuntimeTexturePacker texturePacker);
```
#### Parameters
<a name='TinyLife-Mods-Mod-Initialize(ExtremelySimpleLogger-Logger_MLEM-Data-Content-RawContentManager_MLEM-Data-RuntimeTexturePacker)-logger'></a>
`logger` [ExtremelySimpleLogger.Logger](https://docs.microsoft.com/en-us/dotnet/api/ExtremelySimpleLogger.Logger 'ExtremelySimpleLogger.Logger')  
The logger that can be used to write info about this mod to the console  
  
<a name='TinyLife-Mods-Mod-Initialize(ExtremelySimpleLogger-Logger_MLEM-Data-Content-RawContentManager_MLEM-Data-RuntimeTexturePacker)-content'></a>
`content` [MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager')  
The content manager for this mod  
  
<a name='TinyLife-Mods-Mod-Initialize(ExtremelySimpleLogger-Logger_MLEM-Data-Content-RawContentManager_MLEM-Data-RuntimeTexturePacker)-texturePacker'></a>
`texturePacker` [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker')  
The texture packer that packs added textures into one big texture  
  
