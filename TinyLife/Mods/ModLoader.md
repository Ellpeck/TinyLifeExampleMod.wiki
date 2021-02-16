# [ModLoader](./ModLoader.md)

Namespace: [TinyLife]() > [Mods]()

Assembly: Tiny Life.dll

## Summary
The mod loader loads [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod.md) instances from the [GetModsFolder](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModLoader/GetModsFolder.md).

## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetModsFolder (  ) | Returns a [DirectoryInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/IO/DirectoryInfo.md) pointing to the directory that mods should be put into and loaded from | 
| TryGetModInfo ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), out [`ModInfo`](./ModLoader.md) ) | This method can be used to gather a [ModInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md) for a mod that is currently loaded with the given id.  If no mod with that id is currently loaded, this method returns false and assigns null to [ModInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md). | 


