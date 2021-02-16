# [ColorScheme](./ColorScheme.md)

Namespace: [TinyLife]() > [Utilities]()

Assembly: Tiny Life.dll

Implements [IReadOnlyCollection](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1)\<[Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1)\<[Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable)

## Summary
A color scheme is a list of [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md) instances with which an object can be colored.  By default, a set of color schemes exist (defined in this class), but new ones can be created easily using [Object](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/ColorScheme/Create(System/Object.md).

## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Count | Stores the amount of [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md) instances that are part of this color scheme | 
| Item | Returns the [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md) at the given index in this color scheme | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetEnumerator (  ) |  | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Bricks |  | 
| Ceramics |  | 
| Eyes |  | 
| Flannel |  | 
| Grays |  | 
| Hair |  | 
| Knit1 |  | 
| Knit2 |  | 
| Modern |  | 
| Pastel |  | 
| Plants |  | 
| SimpleWood |  | 
| Skin |  | 
| WarmDark |  | 
| White |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Create ( [`Object`](https://docs.microsoft.com/en-us/dotnet/api/System.Object)[] ) | Create a new color scheme from the given colors.  The colors passed can be of type [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md), [Int32](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Int32.md) or [UInt32](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/UInt32.md). | 
| Load ( [`TextureRegion`](./ColorScheme.md) ) | Loads a color scheme from the given texture region.  Each pixel on the texture region is evaluated and any pixels with an alpha value greater than zero are added to the color scheme. | 


