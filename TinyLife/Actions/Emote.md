# [Emote](./Emote.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

## Summary
An emote is a graphic that can be displayed in a bubble over a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), usually as part of a conversation.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Emote ( [`TextureRegion`](./Emote.md), [`EmoteCategory`](./EmoteCategory.md) ) | Initializes a new emote with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Categories | A combined [EmoteCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/EmoteCategory.md) flag that determines the categories that this emote belongs to | 
| Texture | The texture that is displayed for this emote | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AllCategories | A set of all valid [EmoteCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/EmoteCategory.md) values | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetEmotes ( [`EmoteCategory`](./EmoteCategory.md) ) | Returns a set of all of the emotes in the given combined category flag | 
| GetRandomEmote ( [`EmoteCategory`](./EmoteCategory.md) ) | Returns a random emote from a combined flag of possible categories | 
| Register ( [`Emote`](./Emote.md) ) | Registers a new [Emote](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Emote.md) with the given settings | 


