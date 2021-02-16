# [PaintingType](./PaintingType.md)

Namespace: [TinyLife]() > [Skills]()

Assembly: Tiny Life.dll

## Summary
This class represents a type of [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md) that can be created using the [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md).  Painting types are registered using [PaintingType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/PaintingType/Register(TinyLife/Skills/PaintingType).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| PaintingType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Range`](./PaintingType.md)\<[`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Creates a new painting type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| BaseMarkup | The multiplier with which the created [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md)'s price will be marked up.  Before this multiplier is applied, the level and quality modifiers are also applied. | 
| LevelRange | The [Range-1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MonoGame/Extended/Range-1.md) of levels of the [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) skill that allows creating this painting | 
| Name | The name of this painting type | 
| Texture | The texture that this painting uses.  The texture is loaded from the [GetCustomFurnitureTextures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod/GetCustomFurnitureTextures.md) as "Painting[Name](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/PaintingType.md)"  Note that this texture is just an overlay; the frame and white background are automatically drawn. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Types | All registered [PaintingType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/PaintingType.md) instances in the game and in active mods | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`PaintingType`](./PaintingType.md) ) | Registers a painting type with the given settings to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/PaintingType.md) registry | 


