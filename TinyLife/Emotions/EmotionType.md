# [EmotionType](./EmotionType.md)

Namespace: [TinyLife]() > [Emotions]()

Assembly: Tiny Life.dll

## Summary
An emotion type is a type of feeling that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have.  The emotion that a person has results from that person's applied [EmotionModifier](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md)[Instance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md)s.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| EmotionType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`TextureRegion`](./EmotionType.md), [`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color), [`TypeCategory`](./EmotionType.md) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Category | The [TypeCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType/TypeCategory.md) that this emotion type fits into.  The category is used for ordering and organizing [EmotionModifier](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) instances. | 
| Color | The color that represents this emotion.  The color is used as a backdrop for [EmotionModifier](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) instances of this type. | 
| Icon | This emotion's icon, which is used in the portrait section for a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) that has this emotion | 
| Name | This emotion's name | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Asleep |  | 
| Bored |  | 
| Creative |  | 
| Embarrassed |  | 
| Fine |  | 
| Focused |  | 
| Frisky |  | 
| Happy |  | 
| Sad |  | 
| Stunned |  | 
| Types | A registry of all [EmotionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) instances from the game and mods | 
| Uncomfortable |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`EmotionType`](./EmotionType.md) ) | Registers the given emotion type to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionType.md) registry | 


