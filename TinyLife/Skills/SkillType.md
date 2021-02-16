# [SkillType](./SkillType.md)

Namespace: [TinyLife]() > [Skills]()

Assembly: Tiny Life.dll

## Summary
A skill is an ability that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have which influences their behavior in some way.  The SkillType class contains underlying data for a [Skill](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill.md) instance, like its name and maximum level.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| SkillType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`TextureRegion`](./SkillType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`SkillCategory`](./SkillCategory.md) ) | Creates a new skill type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Categories | The [SkillCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillCategory.md) combined flag that this skill type has.  The skill categories it has are used to determine skill gain from things like the [Creative](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md) personality type. | 
| MaxLevel | The maximum level that this skill can reach.  Most skills should default to 5 or 10 for consistency. | 
| Name | The name of this skill type | 
| Texture | The texture region of this skill type's icon | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetRandomQuality ( [`Person`](./../Objects/Person.md), [`Random`](https://docs.microsoft.com/en-us/dotnet/api/System.Random), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns a semi-randomly generated [Quality](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md) for the given [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) based on their level of this skill.  The higher the skill level is, the more likely it is for higher qualities to be returned. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Charisma |  | 
| Cooking |  | 
| Humor |  | 
| Painting |  | 
| Programming |  | 
| Repair |  | 
| Types | A registry of all skill types that exist in the game and mods.  Use [SkillType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType/Register(TinyLife/Skills/SkillType).md) to register custom skill types. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`SkillType`](./SkillType.md) ) | Registers a new [SkillType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) registry | 


