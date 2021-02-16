# [Mod](./Mod.md)

Namespace: [TinyLife]() > [Mods]()

Assembly: Tiny Life.dll

## Summary
The base class for all Tiny Life mods.  For an example mod, see <see href="https://github.com/Ellpeck/TinyLifeExampleMod" />.  Mods are uniquely identified by their ID. The id is the name of the class that extends [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod.md).

## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Description | The description of this mod, which will be visible in the options menu.  To localize the description, use [Localization](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Localization.md). | 
| Icon | The icon texture region of this mod, which will be visible in the options menu | 
| Name | The display name of this mod, which will be visible in the options menu | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddGameContent ( [`GameImpl`](./../GameImpl.md) ) | Add the content that this mod provides for the given [GameImpl](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) instance. The following ways of content registration are supported:  [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md) to register furniture types,  [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/Register(TinyLife/Actions/ActionType/TypeSettings).md) to register action types,  [Clothes)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes/Register(TinyLife/Objects/Clothes).md) to register clothes (and hair),  [SkillType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType/Register(TinyLife/Skills/SkillType).md) to register skills,  [TextureRegion)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper/Register(System/String,System/Int32,MLEM/Textures/UniformTextureAtlas,Microsoft/Xna/Framework/Point,TinyLife/Utilities/ColorScheme,MLEM/Textures/TextureRegion).md) to register wallpapers,  [TextureRegion)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile/Register(System/String,System/Int32,MLEM/Textures/TextureRegion,TinyLife/Utilities/ColorScheme,System/Single,System/Boolean,System/Boolean,MLEM/Textures/TextureRegion).md) to register tiles. | 
| GetCustomFurnitureTextures (  ) | Return a list of paths (relative to this mod's Content directory) to textures that contain the texture regions used by this mod's custom [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md)s.  Note that the furniture texture needs to have an associated [DataTextureAtlas](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/DataTextureAtlas.md) file in the same location, but with the .atlas file extension.  By default, an empty [IEnumerable-1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Collections/Generic/IEnumerable-1.md) is returned. | 
| Initialize ( [`Logger`](./Mod.md), [`RawContentManager`](./Mod.md), [`RuntimeTexturePacker`](./Mod.md) ) | Initialize the data for this mod, including textures, sounds and other data.  The [RawContentManager](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/Content/RawContentManager.md) is a variation of MonoGame's [ContentManager](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Content/ContentManager.md) and should be used to load mod content. | 


