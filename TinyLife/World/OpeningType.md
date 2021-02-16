# [OpeningType](./OpeningType.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

## Summary
An opening is some sort of extrusion in a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), like a window or a door.  An opening type stores data that can be used to construct a [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Opening.md) instance.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| OpeningType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`TextureRegion`](./OpeningType.md), [`WallMode`](./WallMode.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4)\<[`OpeningType`](./OpeningType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Wall`](./Wall.md), [`Opening`](./Opening.md)>, [`ColorScheme`](./../Utilities/ColorScheme.md), [`TextureRegion`](./OpeningType.md) ) | Creates a new opening type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ColorScheme | The color scheme that opening instances can have when created from this type | 
| Icon | The build mode icon for this object, which represents the category / theme / mod that it comes from.  If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object. | 
| Name | The name of this opening type | 
| Price | The price of this opening | 
| WallMode | The [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) that [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) instances with this opening in it should use for rendering | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Construct ( [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Wall`](./Wall.md) ) | Constructs a new [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Opening.md) instance from this opening type | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Draws this opening in a wall | 
| DrawUi ( [`Element`](./OpeningType.md), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Draws this opening in ui space rather than world space | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Types | A registry for all [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) instances from the game and mods.  Use [OpeningType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType/Register(TinyLife/World/OpeningType).md) to register custom opening types. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`OpeningType`](./OpeningType.md) ) | Registers the given [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) registry | 


