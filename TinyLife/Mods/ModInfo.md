# [ModInfo](./ModInfo.md)

Namespace: [TinyLife]() > [Mods]()

Assembly: Tiny Life.dll

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable)

## Summary
A mod info is a set of properties that every [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md) instance is assigned

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Content | A [RawContentManager](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/Content/RawContentManager.md) that this mod can use to load its content.  This content manager's base directory automatically points to the mod's Content folder. | 
| Id | The id of the mod, which is based on the [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md)'s class name | 
| Logger | The [Logger](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md) that this mod can use to log information about itself.  By default, this logger has the same sinks as the game's logger. | 
| Mod | The actual mod instance | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Dispose (  ) |  | 


