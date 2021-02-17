#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[Mod](./Mod.md 'TinyLife.Mods.Mod')
## Mod.AddGameContent(TinyLife.GameImpl) Method
Add the content that this mod provides for the given [GameImpl](./GameImpl.md 'TinyLife.GameImpl') instance. The following ways of content registration are supported:  
[Register(TinyLife.Objects.FurnitureType.TypeSettings)](./FurnitureType-Register(TypeSettings).md 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)') to register furniture types,  
[Register(TinyLife.Actions.ActionType.TypeSettings)](./ActionType-Register(TypeSettings).md 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)') to register action types,  
[Register(TinyLife.Objects.Clothes)](./Clothes-Register(Clothes).md 'TinyLife.Objects.Clothes.Register(TinyLife.Objects.Clothes)') to register clothes (and hair),  
[Register(TinyLife.Skills.SkillType)](./SkillType-Register(SkillType).md 'TinyLife.Skills.SkillType.Register(TinyLife.Skills.SkillType)') to register skills,  
[Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, TinyLife.Utilities.ColorScheme, MLEM.Textures.TextureRegion)](./Wallpaper-Register(string_int_UniformTextureAtlas_Point_ColorScheme_TextureRegion).md 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, TinyLife.Utilities.ColorScheme, MLEM.Textures.TextureRegion)') to register wallpapers,  
[Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme, float, bool, bool, MLEM.Textures.TextureRegion)](./Tile-Register(string_int_TextureRegion_ColorScheme_float_bool_bool_TextureRegion).md 'TinyLife.World.Tile.Register(string, int, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme, float, bool, bool, MLEM.Textures.TextureRegion)') to register tiles.  
```csharp
public abstract void AddGameContent(TinyLife.GameImpl game);
```
#### Parameters
<a name='TinyLife-Mods-Mod-AddGameContent(TinyLife-GameImpl)-game'></a>
`game` [GameImpl](./GameImpl.md 'TinyLife.GameImpl')  
  
  
