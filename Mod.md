#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods')
## Mod Class
The base class for all Tiny Life mods.  
For an example mod, see [https://github.com/Ellpeck/TinyLifeExampleMod](https://github.com/Ellpeck/TinyLifeExampleMod 'https://github.com/Ellpeck/TinyLifeExampleMod').  
Mods are uniquely identified by their ID. The id is the name of the class that extends [Mod](Mod 'TinyLife.Mods.Mod').  
```csharp
public abstract class Mod
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Mod  
### Properties
<a name='TinyLife_Mods_Mod_Description'></a>
## Mod.Description Property
The description of this mod, which will be visible in the options menu.  
To localize the description, use [Localization](Localization 'TinyLife.Localization').  
```csharp
public abstract string Description { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Mods_Mod_Icon'></a>
## Mod.Icon Property
The icon texture region of this mod, which will be visible in the options menu  
```csharp
public virtual MLEM.Textures.TextureRegion Icon { get; }
```
#### Property Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Mods_Mod_Name'></a>
## Mod.Name Property
The display name of this mod, which will be visible in the options menu  
```csharp
public abstract string Name { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
<a name='TinyLife_Mods_Mod_AddGameContent(TinyLife_GameImpl)'></a>
## Mod.AddGameContent(GameImpl) Method
Add the content that this mod provides for the given [GameImpl](GameImpl 'TinyLife.GameImpl') instance. Some of the supported things to register are:  
[Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)') to register furniture types,  
[Register(TypeSettings)](ActionType#TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)') to register action types,  
[Register(Clothes)](Clothes#TinyLife_Objects_Clothes_Register(TinyLife_Objects_Clothes) 'TinyLife.Objects.Clothes.Register(TinyLife.Objects.Clothes)') to register clothes (and hair),  
[Register(SkillType)](SkillType#TinyLife_Skills_SkillType_Register(TinyLife_Skills_SkillType) 'TinyLife.Skills.SkillType.Register(TinyLife.Skills.SkillType)') to register skills,  
[Register(string, int, UniformTextureAtlas, Point, TextureRegion, ColorScheme[])](Wallpaper#TinyLife_World_Wallpaper_Register(string_int_MLEM_Textures_UniformTextureAtlas_Microsoft_Xna_Framework_Point_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme__) 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[])') to register wallpapers,  
[Register(string, int, TextureRegion, ColorScheme[], float, bool, bool, TextureRegion, Func&lt;Direction2,TextureRegion&gt;)](Tile#TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_) 'TinyLife.World.Tile.Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[], float, bool, bool, MLEM.Textures.TextureRegion, System.Func&lt;MLEM.Misc.Direction2,MLEM.Textures.TextureRegion&gt;)') to register tiles.  
Note that there are a lot of additional things that can be registered in this method.  
```csharp
public abstract void AddGameContent(TinyLife.GameImpl game);
```
#### Parameters
<a name='TinyLife_Mods_Mod_AddGameContent(TinyLife_GameImpl)_game'></a>
`game` [GameImpl](GameImpl 'TinyLife.GameImpl')  
  
  
<a name='TinyLife_Mods_Mod_GetCustomFurnitureTextures()'></a>
## Mod.GetCustomFurnitureTextures() Method
Return a list of paths (relative to this mod's Content directory) to textures that contain the texture regions used by this mod's custom [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')s.  
Note that the furniture texture needs to have an associated [MLEM.Data.DataTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DataTextureAtlas 'MLEM.Data.DataTextureAtlas') file in the same location, but with the .atlas file extension.  
By default, an empty [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') is returned.  
```csharp
public virtual System.Collections.Generic.IEnumerable<string> GetCustomFurnitureTextures();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The custom data texture atlases for this mod's furniture
  
<a name='TinyLife_Mods_Mod_Initialize(ExtremelySimpleLogger_Logger_MLEM_Data_Content_RawContentManager_MLEM_Data_RuntimeTexturePacker)'></a>
## Mod.Initialize(Logger, RawContentManager, RuntimeTexturePacker) Method
Initialize the data for this mod, including textures, sounds and other data.  
The [MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager') is a variation of MonoGame's [Microsoft.Xna.Framework.Content.ContentManager](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Content.ContentManager 'Microsoft.Xna.Framework.Content.ContentManager') and should be used to load mod content.  
```csharp
public abstract void Initialize(ExtremelySimpleLogger.Logger logger, MLEM.Data.Content.RawContentManager content, MLEM.Data.RuntimeTexturePacker texturePacker);
```
#### Parameters
<a name='TinyLife_Mods_Mod_Initialize(ExtremelySimpleLogger_Logger_MLEM_Data_Content_RawContentManager_MLEM_Data_RuntimeTexturePacker)_logger'></a>
`logger` [ExtremelySimpleLogger.Logger](https://docs.microsoft.com/en-us/dotnet/api/ExtremelySimpleLogger.Logger 'ExtremelySimpleLogger.Logger')  
The logger that can be used to write info about this mod to the console
  
<a name='TinyLife_Mods_Mod_Initialize(ExtremelySimpleLogger_Logger_MLEM_Data_Content_RawContentManager_MLEM_Data_RuntimeTexturePacker)_content'></a>
`content` [MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager')  
The content manager for this mod
  
<a name='TinyLife_Mods_Mod_Initialize(ExtremelySimpleLogger_Logger_MLEM_Data_Content_RawContentManager_MLEM_Data_RuntimeTexturePacker)_texturePacker'></a>
`texturePacker` [MLEM.Data.RuntimeTexturePacker](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.RuntimeTexturePacker 'MLEM.Data.RuntimeTexturePacker')  
The texture packer that packs added textures into one big texture
  
  
