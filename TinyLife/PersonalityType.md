# [PersonalityType](./PersonalityType.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
A personality type is a trait that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have.  Each personality type is meant to influence the person's behavior and abilities slightly in a certain way.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| PersonalityType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`TextureRegion`](./PersonalityType.md), [`PersonalityType`](./PersonalityType.md)[] ) | Creates a new personality type with the given name | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisallowedOthers | A set of personality types that cannot be applied together with this one | 
| Name | The name of this personality type.  As this is used for [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md), this name needs to be unique across all installed mods. | 
| Texture | The icon texture for this personality type | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Ambitious |  | 
| AmountPerPerson | The amount of personality types that each [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have | 
| Creative |  | 
| Energetic |  | 
| Lazy |  | 
| Likeable |  | 
| Mean |  | 
| Types | A registry of all of the personality types in the game.  Use [PersonalityType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType/Register(TinyLife/PersonalityType).md) to register custom personality types. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`PersonalityType`](./PersonalityType.md) ) | Registers this personality type to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md) registry | 


