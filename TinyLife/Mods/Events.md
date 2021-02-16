# [Events](./Events.md)

Namespace: [TinyLife]() > [Mods]()

Assembly: Tiny Life.dll

## Summary
A set of events that can be subscribed to by mods to allow for special handling of certain situations.  To have more events added to this list if they're required by your mods, please reach out to Ellpeck.  Note that, for events that use an [EventPhase](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/EventPhase.md), the subscriber needs to make sure that the code only runs for one of the phases, and not both, by checking the current phase.

## Static Events

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| MapObjectDraw | An event that is invoked when a [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is being drawn (in [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/Draw(Microsoft/Xna/Framework/GameTime,Microsoft/Xna/Framework/Graphics/SpriteBatch,System/Boolean).md)) | 
| MapObjectUpdate | An event that is invoked when a [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is updated (in [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md)) | 
| MapUpdate | An event that is invoked when a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) is updated (in [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md)) | 


