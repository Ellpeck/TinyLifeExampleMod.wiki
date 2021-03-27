#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife-Mods 'TinyLife.Mods').[Mod](Mod 'TinyLife.Mods.Mod')
## Mod.AddGameContent(TinyLife.GameImpl) Method
Add the content that this mod provides for the given [GameImpl](GameImpl 'TinyLife.GameImpl') instance. The following ways of content registration are supported:  
[Register(TinyLife.Objects.FurnitureType.TypeSettings)](FurnitureType-Register(TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)') to register furniture types,  
[Register(TinyLife.Actions.ActionType.TypeSettings)](ActionType-Register(TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)') to register action types,  
[Register(TinyLife.Objects.Clothes)](Clothes-Register(Clothes) 'TinyLife.Objects.Clothes.Register(TinyLife.Objects.Clothes)') to register clothes (and hair),  
[Register(TinyLife.Skills.SkillType)](SkillType-Register(SkillType) 'TinyLife.Skills.SkillType.Register(TinyLife.Skills.SkillType)') to register skills,  
[Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[])](Wallpaper-Register(string_int_UniformTextureAtlas_Point_TextureRegion_ColorScheme--) 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[])') to register wallpapers,  
[Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme, float, bool, bool, MLEM.Textures.TextureRegion)](Tile-Register(string_int_TextureRegion_ColorScheme_float_bool_bool_TextureRegion) 'TinyLife.World.Tile.Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme, float, bool, bool, MLEM.Textures.TextureRegion)') to register tiles.  
```csharp
public abstract void AddGameContent(TinyLife.GameImpl game);
```
#### Parameters
<a name='TinyLife-Mods-Mod-AddGameContent(TinyLife-GameImpl)-game'></a>
`game` [GameImpl](GameImpl 'TinyLife.GameImpl')  
  
  
