# [Roof](./Roof.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IPricedObject](./IPricedObject.md)

## Summary
A roof is an object on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that is on a higher level and cannot be interacted with by people

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Roof ( [`RoofType`](./RoofType.md), [`Rectangle`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle), [`Direction2`](./Roof.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Creates a new roof with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Area | The area that this roof covers | 
| Color | The color index in in [WarmDark](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/ColorScheme.md) that this roof uses for its top | 
| Type | The [RoofType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/RoofType.md) that this roof has | 
| Wallpaper | The [Wallpaper](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) that is applied to this roof.  This defaults to the Default wallpaper. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Rotation | The rotation that this roof has.  This is only relevant for roofs that don't have the [Flat](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/RoofType.md) type. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetPrice (  ) |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Map`](./Map.md), [`RoofType`](./RoofType.md), [`Rectangle`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle), [`Direction2`](./Roof.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Wallpaper`](./Wallpaper.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Draws the given [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) in world space | 
| DrawUi ( [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Element`](./Roof.md), [`RoofType`](./RoofType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Draws a [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) in ui space, only drawing a 1x1 area of it | 
| GenerateRoof ( [`Room`](./Room.md) ) | Generates the roofing for the given [Room](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) and adds it to the map.  The generated roofing is split into as few separate parts as possible by ordering the tiles the room covers. | 
| GetPriceByType ( [`RoofType`](./RoofType.md) ) | Returns the price of the given [RoofType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/RoofType.md) | 


